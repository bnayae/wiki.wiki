- Get Current user
```bash
aws sts get-caller-identity
```

- Add Cluster to local context
```bash
aws eks update-kubeconfig --region us-east-2 --name cluster_name --alias alias_name
```

- [Set Kubectl's Permission to other users](https://aws.amazon.com/premiumsupport/knowledge-center/amazon-eks-cluster-access/)
  - Edit aws-auth
    - `eksctl get iamidentitymapping --cluster my-cluster --region=region-code`
    - Add Mapping
    Replace my-role with your role name. Replace eks-console-dashboard-full-access-group with the name of the group specified in your Kubernetes rolebinding or clusterrolebinding. Replace 111122223333 with your account ID.
    ```bash
    eksctl create iamidentitymapping \
        --cluster my-cluster \
        --region=region-code \
        --arn arn:aws:iam::111122223333:role/my-role \
        --group eks-console-dashboard-full-access-group \
        --no-duplicate-arns
    ````
  - [St the config map](https://docs.aws.amazon.com/eks/latest/userguide/add-user-role.html)
    - Describe configmap `kubectl describe -n kube-system configmap/aws-auth`
    - Get all roles `kubectl get roles -A`
    - Get cluster's roles `kubectl get clusterroles`
    - Get role-binding `kubectl get rolebindings -A`
    - Get cluster role-binding `kubectl get clusterrolebindings`

- Cleanup cluster
  - [Delete load balancer](https://us-east-2.console.aws.amazon.com/ec2/v2/home?region=us-east-2#LoadBalancers:sort=loadBalancerName)
  - `eksctl delete --region us-east-2 cluster --name CLUSTER_NAME`

- EC2
  - [Types](https://aws.amazon.com/ec2/instance-types/)
    - [Instance Type Explorer](https://aws.amazon.com/ec2/instance-explorer/?ec2-instances-cards.sort-by=item.additionalFields.category-order&ec2-instances-cards.sort-order=asc&awsf.ec2-instances-filter-category=*all&awsf.ec2-instances-filter-processors=*all&awsf.ec2-instances-filter-accelerators=*all&awsf.ec2-instances-filter-capabilities=*all)
  - Pricing
    - [Option 1](https://instances.vantage.sh/?cost_duration=monthly&selected=r5n.12xlarge)
    - [Option 2](https://aws.amazon.com/ec2/pricing/on-demand/)
    - [Option 3](https://ec2instances.github.io/)
    
   
## Ingress

- [Using a Network Load Balancer with the NGINX Ingress Controller on Amazon EKS](https://aws.amazon.com/blogs/opensource/network-load-balancer-nginx-ingress-controller-eks/)
  - Installation:  
    ```bash
    kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.3.0/deploy/static/provider/aws/deploy.yaml
    ```
    - [Guide](https://kubernetes.github.io/ingress-nginx/deploy/#aws)
    - [Apply Ingress controller](https://github.com/kubernetes/ingress-nginx)

- Attach Cloudflare to AWS
  - Setting Cloudflare:
    - Take the load balancer DNS (EC2 on was console)
    ![image](https://user-images.githubusercontent.com/3382669/181188433-3c834059-227a-4d15-b916-c5e96b324564.png)
    - Pasete it to the domain's CNAME 
    ![image](https://user-images.githubusercontent.com/3382669/181189028-3f7da65e-353c-45d4-a41a-95e8047b29b7.png)
  - [Nginx + Cloudflare](https://cert-manager.io/docs/configuration/acme/dns01/cloudflare/)

## Deploy all common services (and DBs)

Use `All (Dbs, monitoring, etc.)` action on [dev-ops-workflows](https://github.com/weknow-network/dev-ops-workflows/actions/workflows/test-ingress.yml)

# Cleanup Resources
- [VPC & Network resources](https://aws.amazon.com/premiumsupport/knowledge-center/troubleshoot-dependency-error-delete-vpc/#:~:text=In%20the%20navigation%20pane%2C%20under,Delete%20the%20associated%20resources.)  
  [Delete Order](https://www.linkedin.com/pulse/manually-delete-aws-vpc-ashish-gupta/)
  - [Load Balancer](https://us-east-2.console.aws.amazon.com/ec2/home?region=us-east-2#LoadBalancers:sort=loadBalancerName)
  - Remove DHCP Option set: To do that select VPC -> "Edit DHCP option sets" and remove the association first -> In the drop down select "No DHCP option set"
  - [Security Group](https://us-east-2.console.aws.amazon.com/ec2/home?region=us-east-2#SecurityGroups:)
  - [Target Groups](https://us-east-2.console.aws.amazon.com/ec2/home?region=us-east-2#TargetGroups)
  - [Route Table]()
    <img src="https://user-images.githubusercontent.com/3382669/189856205-9ad7cd31-62a2-4771-9ee1-018c8f3d65ad.png" width="800"/>
  - [Subnets](https://us-east-2.console.aws.amazon.com/vpc/home?region=us-east-2#subnets:)  
    <img src="https://user-images.githubusercontent.com/3382669/189852510-c7871a14-1926-4239-953e-8b29af6bc30b.png" width="800"/>
  - [VPCs](https://us-east-2.console.aws.amazon.com/vpc/home?region=us-east-2#vpcs:)  
    <img src="https://user-images.githubusercontent.com/3382669/189854884-c812f746-71a5-477b-a73c-20ddd7ac040e.png" width="800"/>
  - [Internet gateways](https://us-east-2.console.aws.amazon.com/vpc/home?region=us-east-2#igws:)  
    <img src="https://user-images.githubusercontent.com/3382669/189854065-05cd6082-2bd7-4716-9245-539c2f7a333e.png" width="800"/>
- [Cleanup Volumes](https://aws.amazon.com/blogs/mt/controlling-your-aws-costs-by-deleting-unused-amazon-ebs-volumes/)

# Cluster migration checklist
- [ ] Map new Cloudflare CNAME
- [ ] Update `cert-prod-wildcard` under `cert-manager` namespace to match the CNAME 
- [ ] CI EKS: Change the default cluster name

