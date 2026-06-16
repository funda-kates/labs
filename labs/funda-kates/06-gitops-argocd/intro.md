# Lab 06 — GitOps with ArgoCD

Push-based CI/CD pipelines push changes *to* the cluster. GitOps flips this: the cluster *pulls* its desired state from Git, and a controller continuously reconciles what's running against what's declared in the repository.

**What you'll do:**

- Log into the ArgoCD UI
- Create an ArgoCD Application pointing to a GitHub repository
- Sync the application and verify it deploys correctly
- Make a change in Git and watch ArgoCD apply it automatically

**Extension (optional):** Manually modify a live resource to create drift, then watch ArgoCD detect and correct it.

---

**Pre-requisite:** You will need a GitHub account and a fork of the lab template repository. Your instructor will provide the template repo URL before this session.

**Environment setup:** ArgoCD is being installed in the background while you read this. It will be ready by the time you reach Step 1 (~2 minutes).
