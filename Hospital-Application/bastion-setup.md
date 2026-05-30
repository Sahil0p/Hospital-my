# Bastion Host Setup

Direct access to the private EKS cluster nodes is not permitted. 

After running `eksctl create cluster -f eksctl-cluster.yaml`, `eksctl` will create a new VPC with public and private subnets.

To create the Bastion Host:
1. Open the **AWS Console > EC2**.
2. Click **Launch Instances**.
3. Name it `hospital-bastion`.
4. Select Amazon Linux 2023 AMI.
5. Instance Type: `t3.micro`.
6. Select an existing Key Pair (or create a new one).
7. Under **Network settings**:
   - Select the VPC created by `eksctl` (usually named `eksctl-hospital-cluster-cluster/VPC`).
   - Select one of the **Public Subnets**.
   - Enable **Auto-assign public IP**.
   - Create a Security Group allowing SSH (port 22) from your IP.
8. Click **Launch instance**.

Once launched:
1. Find the private IP of the Bastion Host.
2. Ensure the EKS Node Security Group allows traffic from the Bastion Host Security Group (usually Port 22 if you need SSH to nodes, or 443 for kubectl).
3. Connect to the Bastion via SSH:
   ```bash
   ssh -i your-key.pem ec2-user@<BASTION_PUBLIC_IP>
   ```
4. Install `kubectl` on the Bastion Host to manage the cluster securely.
