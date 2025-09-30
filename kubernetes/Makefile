NAME = iac-testing
VERSION = 1.0.0
GCP = gcloud
ZONE = europe-west1-b
K8S = kubectl

.PHONY: info

info:
	@echo "Testing Infrastructure as Code"

prepare:
	@$(GCP) config set compute/zone $(ZONE)
	@$(GCP) config set container/use_client_certificate False

cluster:
	@echo "Create GKE Cluster"
	# --[no-]enable-basic-auth --[no-]issue-client-certificate
	# Safety check: prevent running against production projects
	@PROJECT=$$(gcloud config get-value project); \
	if echo "$$PROJECT" | grep -iE "(prod|production|live|staging|stage)" > /dev/null; then \
		echo "ERROR: Cannot run against production-like project. Current project: $$PROJECT"; \
		echo "This appears to be a production environment. Please use a development/test project."; \
		exit 1; \
	fi; \
	echo "Running against project: $$PROJECT"
	@$(GCP) container clusters create $(NAME) --num-nodes=5 --enable-autoscaling --min-nodes=5 --max-nodes=10
	# Create namespace-scoped role binding with minimal permissions for testing
	@$(K8S) create namespace test-namespace --dry-run=client -o yaml | $(K8S) apply -f -
	@$(K8S) create rolebinding test-admin-binding --clusterrole=edit --user=$$(gcloud config get-value core/account) --namespace=test-namespace
	@$(K8S) cluster-info

test:
	@go test

cleanup-rbac:
	@echo "Cleaning up RBAC resources"
	@$(K8S) delete rolebinding test-admin-binding --namespace=test-namespace --ignore-not-found=true
	@$(K8S) delete namespace test-namespace --ignore-not-found=true

gcloud-login:
	@$(GCP) auth application-default login

access-token:
	@$(GCP) config config-helper --format=json | jq .credential.access_token

destroy: cleanup-rbac
	@$(GCP) container clusters delete $(NAME) --async --quiet
