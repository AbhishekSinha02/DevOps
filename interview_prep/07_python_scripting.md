# Python Scripting for DevOps
### Your Mentor Says: *"Python is the duct tape of DevOps. When a shell script gets too complex and a full app is overkill, Python is exactly right."*

---

## Python in Azure DevOps Pipelines

```yaml
# Run Python in a pipeline step
steps:
  - task: UsePythonVersion@0
    inputs:
      versionSpec: '3.11'
      addToPath: true

  - script: |
      pip install -r requirements-devops.txt
      python scripts/deploy-checker.py --env prod
    displayName: Run deployment checker
```

---

## Q&A Section

---

### Q1. How do you interact with Azure using the Python SDK?

**Answer:**

```python
# requirements.txt
# azure-identity>=1.15.0
# azure-mgmt-resource>=23.0.0
# azure-mgmt-web>=7.0.0
# azure-mgmt-containerregistry>=10.0.0
# azure-keyvault-secrets>=4.7.0

from azure.identity import DefaultAzureCredential, ClientSecretCredential
from azure.mgmt.resource import ResourceManagementClient
from azure.mgmt.web import WebSiteManagementClient
from azure.keyvault.secrets import SecretClient

# ─── Authentication ───────────────────────────────────────────────
# DefaultAzureCredential tries: Managed Identity → Azure CLI → Environment vars
credential = DefaultAzureCredential()

# Explicit Service Principal (for CI/CD where env vars set)
# ARM_CLIENT_ID, ARM_CLIENT_SECRET, ARM_TENANT_ID
import os
credential = ClientSecretCredential(
    tenant_id=os.environ["ARM_TENANT_ID"],
    client_id=os.environ["ARM_CLIENT_ID"],
    client_secret=os.environ["ARM_CLIENT_SECRET"]
)

SUBSCRIPTION_ID = os.environ["AZURE_SUBSCRIPTION_ID"]

# ─── List Resource Groups ─────────────────────────────────────────
resource_client = ResourceManagementClient(credential, SUBSCRIPTION_ID)

print("Resource Groups:")
for rg in resource_client.resource_groups.list():
    print(f"  {rg.name} — {rg.location} — {rg.tags}")

# ─── Read Key Vault Secret ────────────────────────────────────────
kv_url = "https://kv-myapp-prod.vault.azure.net"
secret_client = SecretClient(vault_url=kv_url, credential=credential)

db_password = secret_client.get_secret("DatabasePassword").value

# ─── Restart Web App ──────────────────────────────────────────────
web_client = WebSiteManagementClient(credential, SUBSCRIPTION_ID)
web_client.web_apps.restart("rg-prod", "myapp-api-prod")
print("App service restarted")
```

---

### Q2. Write a Python script to validate a deployment and roll back if health checks fail.

**Answer:**

```python
# deployment_validator.py
import time
import sys
import requests
import logging
from dataclasses import dataclass
from azure.identity import DefaultAzureCredential
from azure.mgmt.web import WebSiteManagementClient

logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s [%(levelname)s] %(message)s'
)
log = logging.getLogger(__name__)


@dataclass
class DeploymentConfig:
    subscription_id: str
    resource_group: str
    app_name: str
    prod_slot: str = "production"
    staging_slot: str = "staging"
    health_endpoint: str = "/health"
    max_retries: int = 12
    retry_interval_sec: int = 10


def health_check(url: str, timeout: int = 10) -> tuple[bool, int]:
    try:
        response = requests.get(url, timeout=timeout)
        return response.status_code == 200, response.status_code
    except requests.RequestException as e:
        log.warning(f"Request failed: {e}")
        return False, 0


def wait_for_healthy(base_url: str, config: DeploymentConfig) -> bool:
    health_url = f"{base_url}{config.health_endpoint}"
    log.info(f"Waiting for health: {health_url}")
    
    for attempt in range(1, config.max_retries + 1):
        healthy, status = health_check(health_url)
        if healthy:
            log.info(f"Health check passed on attempt {attempt}")
            return True
        log.warning(
            f"Attempt {attempt}/{config.max_retries}: "
            f"HTTP {status} — retrying in {config.retry_interval_sec}s"
        )
        if attempt < config.max_retries:
            time.sleep(config.retry_interval_sec)
    
    return False


def swap_slots(client: WebSiteManagementClient, config: DeploymentConfig,
               source: str, target: str) -> None:
    log.info(f"Swapping slot: {source} → {target}")
    poller = client.web_apps.begin_swap_slot_with_production(
        resource_group_name=config.resource_group,
        name=config.app_name,
        slot=source,
        slot_swap_entity={"preserveVnet": True, "targetSlot": target}
    )
    poller.result()
    log.info("Slot swap complete")


def deploy_and_validate(config: DeploymentConfig) -> bool:
    credential = DefaultAzureCredential()
    client = WebSiteManagementClient(credential, config.subscription_id)
    
    staging_url = (
        f"https://{config.app_name}-{config.staging_slot}.azurewebsites.net"
    )
    prod_url = f"https://{config.app_name}.azurewebsites.net"
    
    # Step 1: Validate staging slot before swap
    log.info("=== Phase 1: Validating staging slot ===")
    if not wait_for_healthy(staging_url, config):
        log.error("Staging health check failed — aborting deployment")
        return False
    
    # Step 2: Swap staging → production
    log.info("=== Phase 2: Swapping to production ===")
    swap_slots(client, config, config.staging_slot, config.prod_slot)
    
    # Give app time to warm up after swap
    time.sleep(15)
    
    # Step 3: Validate production after swap
    log.info("=== Phase 3: Validating production ===")
    if not wait_for_healthy(prod_url, config):
        log.error("Production health check failed — initiating rollback!")
        
        # Rollback: swap back
        swap_slots(client, config, config.staging_slot, config.prod_slot)
        log.info("Rollback complete. Previous version restored.")
        return False
    
    log.info("=== Deployment successful! ===")
    return True


if __name__ == "__main__":
    import argparse
    
    parser = argparse.ArgumentParser(description="Deploy and validate Azure App Service")
    parser.add_argument("--subscription", required=True)
    parser.add_argument("--resource-group", required=True)
    parser.add_argument("--app-name", required=True)
    args = parser.parse_args()
    
    config = DeploymentConfig(
        subscription_id=args.subscription,
        resource_group=args.resource_group,
        app_name=args.app_name,
    )
    
    success = deploy_and_validate(config)
    sys.exit(0 if success else 1)
```

---

### Q3. How do you use Python to interact with the Azure DevOps REST API?

**Answer:**

```python
# azure_devops_client.py
import base64
import json
import os
from typing import Any
import requests


class AzureDevOpsClient:
    """Thin wrapper around the Azure DevOps REST API."""
    
    def __init__(self, org: str, project: str, pat: str):
        self.base_url = f"https://dev.azure.com/{org}/{project}/_apis"
        encoded = base64.b64encode(f":{pat}".encode()).decode()
        self.headers = {
            "Authorization": f"Basic {encoded}",
            "Content-Type": "application/json"
        }
    
    def _get(self, path: str, **params) -> Any:
        params.setdefault("api-version", "7.1")
        response = requests.get(
            f"{self.base_url}/{path}",
            headers=self.headers,
            params=params
        )
        response.raise_for_status()
        return response.json()
    
    def _post(self, path: str, body: dict) -> Any:
        response = requests.post(
            f"{self.base_url}/{path}?api-version=7.1",
            headers=self.headers,
            json=body
        )
        response.raise_for_status()
        return response.json()
    
    def get_pipelines(self) -> list[dict]:
        return self._get("pipelines")["value"]
    
    def trigger_pipeline(self, pipeline_id: int, branch: str = "main",
                         variables: dict | None = None) -> dict:
        body = {
            "resources": {
                "repositories": {
                    "self": {"refName": f"refs/heads/{branch}"}
                }
            }
        }
        if variables:
            body["variables"] = {
                k: {"value": v} for k, v in variables.items()
            }
        return self._post(f"pipelines/{pipeline_id}/runs", body)
    
    def get_run_status(self, pipeline_id: int, run_id: int) -> dict:
        return self._get(f"pipelines/{pipeline_id}/runs/{run_id}")
    
    def create_work_item(self, item_type: str, title: str, 
                         description: str = "") -> dict:
        path = f"wit/workitems/${item_type}"
        body = [
            {"op": "add", "path": "/fields/System.Title", "value": title},
            {"op": "add", "path": "/fields/System.Description", "value": description},
        ]
        response = requests.post(
            f"https://dev.azure.com/{self.org}/{self.project}/_apis/{path}?api-version=7.1",
            headers={**self.headers, "Content-Type": "application/json-patch+json"},
            json=body
        )
        response.raise_for_status()
        return response.json()


# ─── Usage ────────────────────────────────────────────────────────
client = AzureDevOpsClient(
    org="myorg",
    project="MyProject",
    pat=os.environ["AZURE_DEVOPS_PAT"]
)

# Trigger a pipeline with custom variables
run = client.trigger_pipeline(
    pipeline_id=42,
    branch="main",
    variables={"environment": "staging", "imageTag": "v1.2.3"}
)
print(f"Pipeline triggered. Run ID: {run['id']}")

# Poll until complete
import time
while True:
    status = client.get_run_status(42, run["id"])
    state = status["state"]
    result = status.get("result", "unknown")
    print(f"State: {state}, Result: {result}")
    
    if state == "completed":
        if result != "succeeded":
            raise RuntimeError(f"Pipeline failed with result: {result}")
        break
    time.sleep(15)
```

---

### Q4. Write a Python script to parse Terraform plan output and post it as a PR comment.

**Answer:**

```python
# tf_plan_commenter.py
"""
Parse terraform plan JSON output and post a formatted summary
as an Azure DevOps PR comment.
"""

import json
import os
import sys
import subprocess
import requests
import base64


def run_terraform_plan() -> dict:
    """Run terraform plan and return parsed JSON output."""
    # Generate JSON plan
    subprocess.run(
        ["terraform", "plan", "-out=tfplan.bin", "-input=false"],
        check=True
    )
    result = subprocess.run(
        ["terraform", "show", "-json", "tfplan.bin"],
        capture_output=True, text=True, check=True
    )
    return json.loads(result.stdout)


def summarize_plan(plan: dict) -> str:
    """Convert terraform plan JSON into a human-readable markdown summary."""
    changes = plan.get("resource_changes", [])
    
    to_add = [c for c in changes if "create" in c["change"]["actions"]]
    to_change = [c for c in changes if "update" in c["change"]["actions"]]
    to_delete = [c for c in changes if "delete" in c["change"]["actions"]]
    no_change = [c for c in changes if c["change"]["actions"] == ["no-op"]]
    
    lines = [
        "## Terraform Plan Summary",
        "",
        f"| Action | Count |",
        f"|--------|-------|",
        f"| ➕ Create | {len(to_add)} |",
        f"| 🔄 Update | {len(to_change)} |",
        f"| ❌ Destroy | **{len(to_delete)}** |",
        f"| ✅ No change | {len(no_change)} |",
        "",
    ]
    
    if to_delete:
        lines += ["### ⚠️ Resources to be DESTROYED", ""]
        for r in to_delete:
            lines.append(f"- `{r['type']}.{r['name']}` in `{r['module_address'] or 'root'}`")
        lines.append("")
    
    if to_add:
        lines += ["### Resources to be Created", ""]
        for r in to_add:
            lines.append(f"- `{r['type']}.{r['name']}`")
        lines.append("")
    
    if to_change:
        lines += ["<details><summary>Resources to be Updated</summary>", ""]
        for r in to_change:
            lines.append(f"- `{r['type']}.{r['name']}`")
        lines.append("</details>")
    
    return "\n".join(lines)


def post_pr_comment(comment: str) -> None:
    """Post a comment to the current Azure DevOps PR."""
    org = os.environ["SYSTEM_TEAMFOUNDATIONCOLLECTIONURI"].rstrip("/")
    project = os.environ["SYSTEM_TEAMPROJECT"]
    pr_id = os.environ["SYSTEM_PULLREQUEST_PULLREQUESTID"]
    repo_id = os.environ["BUILD_REPOSITORY_ID"]
    token = os.environ["SYSTEM_ACCESSTOKEN"]
    
    encoded = base64.b64encode(f":{token}".encode()).decode()
    headers = {
        "Authorization": f"Basic {encoded}",
        "Content-Type": "application/json"
    }
    
    url = (f"{org}/{project}/_apis/git/repositories/{repo_id}"
           f"/pullRequests/{pr_id}/threads?api-version=7.1")
    
    body = {
        "comments": [{"parentCommentId": 0, "content": comment, "commentType": 1}],
        "status": 1
    }
    
    response = requests.post(url, headers=headers, json=body)
    response.raise_for_status()
    print(f"Comment posted to PR #{pr_id}")


if __name__ == "__main__":
    plan = run_terraform_plan()
    summary = summarize_plan(plan)
    print(summary)
    
    # Only post comment when running in a PR pipeline
    if os.environ.get("SYSTEM_PULLREQUEST_PULLREQUESTID"):
        post_pr_comment(summary)
    else:
        print("Not in a PR context — skipping comment.")
```

---

### Q5. How do you write a Python script to manage Azure DevOps variable groups via API?

**Answer:**

```python
# manage_variable_groups.py
"""
Sync variable groups from a config file to Azure DevOps.
Useful for environment promotion (copy dev vars to prod with modifications).
"""

import os
import json
import base64
import requests
from typing import Any


class VariableGroupManager:
    
    def __init__(self, org: str, project: str, pat: str):
        self.url = f"https://dev.azure.com/{org}/{project}/_apis/distributedtask/variablegroups"
        encoded = base64.b64encode(f":{pat}".encode()).decode()
        self.headers = {
            "Authorization": f"Basic {encoded}",
            "Content-Type": "application/json"
        }
    
    def list_groups(self) -> list[dict]:
        r = requests.get(f"{self.url}?api-version=7.1", headers=self.headers)
        r.raise_for_status()
        return r.json()["value"]
    
    def get_group_by_name(self, name: str) -> dict | None:
        groups = self.list_groups()
        return next((g for g in groups if g["name"] == name), None)
    
    def create_group(self, name: str, variables: dict[str, Any],
                     description: str = "") -> dict:
        body = {
            "name": name,
            "description": description,
            "type": "Vsts",
            "variables": {
                k: {"value": str(v["value"]), "isSecret": v.get("isSecret", False)}
                for k, v in variables.items()
            }
        }
        r = requests.post(f"{self.url}?api-version=7.1", 
                         headers=self.headers, json=body)
        r.raise_for_status()
        print(f"Created variable group: {name}")
        return r.json()
    
    def update_group(self, group_id: int, variables: dict[str, Any]) -> dict:
        # Merge new variables with existing (don't overwrite secrets)
        existing = self.get_group_by_id(group_id)
        merged = {**existing["variables"]}
        
        for k, v in variables.items():
            if isinstance(v, dict):
                merged[k] = {"value": str(v["value"]), 
                             "isSecret": v.get("isSecret", False)}
            else:
                merged[k] = {"value": str(v)}
        
        body = {**existing, "variables": merged}
        r = requests.put(
            f"{self.url}/{group_id}?api-version=7.1",
            headers=self.headers, json=body
        )
        r.raise_for_status()
        print(f"Updated variable group ID {group_id}")
        return r.json()
    
    def get_group_by_id(self, group_id: int) -> dict:
        r = requests.get(f"{self.url}/{group_id}?api-version=7.1",
                        headers=self.headers)
        r.raise_for_status()
        return r.json()
    
    def upsert_group(self, name: str, variables: dict, description: str = "") -> dict:
        existing = self.get_group_by_name(name)
        if existing:
            return self.update_group(existing["id"], variables)
        return self.create_group(name, variables, description)


# ─── Usage: sync from config file ────────────────────────────────
if __name__ == "__main__":
    mgr = VariableGroupManager(
        org="myorg",
        project="MyProject",
        pat=os.environ["AZURE_DEVOPS_PAT"]
    )
    
    # Load config from file
    with open("variable-groups.json") as f:
        config = json.load(f)
    
    # Example config structure:
    # {
    #   "myapp-prod-vars": {
    #     "description": "Production variables for myapp",
    #     "variables": {
    #       "APP_ENV": {"value": "production"},
    #       "LOG_LEVEL": {"value": "warn"},
    #       "DB_HOST": {"value": "db-prod.postgres.database.azure.com"}
    #     }
    #   }
    # }
    
    for group_name, group_config in config.items():
        mgr.upsert_group(
            name=group_name,
            variables=group_config["variables"],
            description=group_config.get("description", "")
        )
    
    print("All variable groups synced.")
```

---

### Q6. How do you use Python to parse and validate YAML pipeline files?

**Answer:**

```python
# pipeline_validator.py
"""
Validate Azure Pipelines YAML files for common mistakes
before pushing to the repo.
"""

import sys
import yaml
from pathlib import Path
from typing import Any


class PipelineValidator:
    
    def __init__(self):
        self.errors: list[str] = []
        self.warnings: list[str] = []
    
    def error(self, msg: str):
        self.errors.append(f"ERROR: {msg}")
    
    def warn(self, msg: str):
        self.warnings.append(f"WARN: {msg}")
    
    def validate(self, pipeline: dict, filename: str) -> bool:
        self.errors.clear()
        self.warnings.clear()
        
        self._check_trigger(pipeline)
        self._check_stages(pipeline)
        self._check_secrets(pipeline, filename)
        self._check_pool(pipeline)
        
        for msg in self.warnings:
            print(f"  {msg}")
        for msg in self.errors:
            print(f"  {msg}")
        
        return len(self.errors) == 0
    
    def _check_trigger(self, p: dict):
        if "trigger" not in p and "schedules" not in p and "pr" not in p:
            self.warn("No trigger defined — pipeline must be run manually")
    
    def _check_stages(self, p: dict):
        stages = p.get("stages", [])
        if not stages:
            return
        
        for stage in stages:
            name = stage.get("stage", "unknown")
            
            # Check for deployment jobs
            for job in stage.get("jobs", []):
                if "deployment" in job:
                    if "environment" not in job:
                        self.error(
                            f"Stage '{name}': deployment job missing 'environment'"
                        )
                    
                    # Check prod deployments have condition
                    env = str(job.get("environment", ""))
                    if "prod" in env.lower() and "condition" not in stage:
                        self.warn(
                            f"Stage '{name}': prod deployment has no condition check"
                        )
                
                # Check for hardcoded secrets in script steps
                for step in job.get("steps", []):
                    script = step.get("script", "") or step.get("bash", "")
                    self._scan_for_secrets(script, name)
    
    def _scan_for_secrets(self, text: str, context: str):
        suspicious_patterns = [
            "password=", "secret=", "apikey=", "api_key=",
            "connectionstring=", "accountkey="
        ]
        text_lower = text.lower()
        for pattern in suspicious_patterns:
            if pattern in text_lower:
                # Check it's using a variable reference, not hardcoded
                idx = text_lower.index(pattern)
                value_start = idx + len(pattern)
                value = text[value_start:value_start + 30]
                if not value.startswith("$(") and not value.startswith("${{"):
                    self.error(
                        f"Stage '{context}': possible hardcoded secret near '{pattern}'"
                    )
    
    def _check_pool(self, p: dict):
        pool = p.get("pool")
        if pool and isinstance(pool, dict):
            if pool.get("vmImage") == "ubuntu-latest":
                self.warn(
                    "Using 'ubuntu-latest' — pin to a specific version for reproducibility"
                )
    
    def _check_secrets(self, p: dict, filename: str):
        content = yaml.dump(p)
        if "password:" in content.lower() or "secret:" in content.lower():
            self.warn(f"File '{filename}': found 'password' or 'secret' key — ensure it's a variable reference")


def main():
    pipeline_files = list(Path(".").glob("**/*pipeline*.yml")) + \
                     list(Path(".").glob("**/*pipeline*.yaml"))
    
    validator = PipelineValidator()
    all_passed = True
    
    for file in pipeline_files:
        print(f"\nValidating: {file}")
        with open(file) as f:
            try:
                pipeline = yaml.safe_load(f)
            except yaml.YAMLError as e:
                print(f"  ERROR: Invalid YAML — {e}")
                all_passed = False
                continue
        
        passed = validator.validate(pipeline, str(file))
        if not passed:
            all_passed = False
    
    sys.exit(0 if all_passed else 1)


if __name__ == "__main__":
    main()
```

---

### Q7. How do you handle retries and error handling in Python DevOps scripts?

**Answer:**

```python
# retry_utils.py
import time
import functools
import logging
from typing import Callable, TypeVar, Any

log = logging.getLogger(__name__)
T = TypeVar("T")


def retry(
    max_attempts: int = 3,
    delay_sec: float = 5.0,
    backoff: float = 2.0,
    exceptions: tuple = (Exception,)
) -> Callable:
    """Decorator: retry a function on failure with exponential backoff."""
    def decorator(func: Callable) -> Callable:
        @functools.wraps(func)
        def wrapper(*args, **kwargs) -> Any:
            wait = delay_sec
            last_exc = None
            
            for attempt in range(1, max_attempts + 1):
                try:
                    return func(*args, **kwargs)
                except exceptions as e:
                    last_exc = e
                    if attempt < max_attempts:
                        log.warning(
                            f"{func.__name__} failed (attempt {attempt}/{max_attempts}): "
                            f"{e}. Retrying in {wait:.1f}s..."
                        )
                        time.sleep(wait)
                        wait *= backoff
                    else:
                        log.error(f"{func.__name__} failed after {max_attempts} attempts")
            
            raise last_exc
        return wrapper
    return decorator


# ─── Usage ────────────────────────────────────────────────────────
import requests
from azure.core.exceptions import ServiceRequestError

@retry(max_attempts=5, delay_sec=10, backoff=1.5,
       exceptions=(requests.RequestException, ServiceRequestError))
def deploy_to_slot(app_name: str, rg: str, slot: str, image: str) -> dict:
    """Deploy container image to App Service slot."""
    response = requests.post(
        f"https://management.azure.com/subscriptions/{SUBSCRIPTION_ID}"
        f"/resourceGroups/{rg}/providers/Microsoft.Web/sites/{app_name}"
        f"/slots/{slot}/config/web",
        headers={"Authorization": f"Bearer {get_token()}"},
        json={"properties": {"linuxFxVersion": f"DOCKER|{image}"}},
        timeout=30
    )
    response.raise_for_status()
    return response.json()
```

---

*Next: `08_troubleshooting.md` — Real-world failure scenarios and how to fix them*
