# Django CRM Kubernetes Deployment - Group 5

**Team Members:**  
- Suman Kumari Jakhar  
- Preethi Jakhar  
- Keerthana Garimella  

## Assignment Parts

### Part 1: Repository Setup
Push this repo to your Gitea and add teammates as collaborators.

### Part 2: NFS Storage
Edit `nfs-pv-pvc.yaml` with your TrueNAS IP and NFS path, then apply:
```bash
kubectl apply -f nfs-pv-pvc.yaml
```

### Part 3: Jenkins Pipeline
Edit `Jenkinsfile` with your Gitea Docker registry URL, image name, and credentials ID.  
Pipeline builds & pushes the image on code push.

### Part 4: Cloudflared Ingress
Edit `cloudflared-ingress.yaml` with your Cloudflared token and domain, then apply:
```bash
kubectl apply -f cloudflared-ingress.yaml
```

### Part 5: Helm Deployment
Convert docker-compose to Helm (already generated) and deploy:
```bash
ansible-playbook up.yml
```
To remove:
```bash
ansible-playbook down.yml
```

---
**Replace placeholders in files before running.**
