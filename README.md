# EKS-Cluster Creating

# Step - 1 
## Create Client Machine

Go to AWS 

Launch ec2 instance

connect machine

Now install 

## Install aws cli 

sudo apt update

curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"

apt install unzip 

unzip awscliv2.zip

sudo ./aws/install

sudo snap install aws-cli --classic

aws cli is install now install eksctl 

check version

aws cli --version

## Install eksctl

curl -O https://s3.us-west-2.amazonaws.com/amazon-eks/1.34.1/2025-09-19/bin/linux/amd64/kubectl

(Optional)  curl -O https://s3.us-west-2.amazonaws.com/amazon-eks/1.34.1/2025-09-19/bin/linux/amd64/kubectl.sha256
tar -xzf eksctl_$PLATFORM.tar.gz -C /tmp && rm eksctl_$PLATFORM.tar.gz

(Optional) sha256sum -c kubectl.sha256

chmod +x ./kubectl

mkdir -p $HOME/bin && cp ./kubectl $HOME/bin/kubectl && export PATH=$HOME/bin:$PATH

After installing eksctl, now install kubectl 

Now check version

eksctl 

## Install Kubectl

curl -O https://s3.us-west-2.amazonaws.com/amazon-eks/1.34.1/2025-09-19/bin/linux/amd64/kubectl

(Optional) curl -O https://s3.us-west-2.amazonaws.com/amazon-eks/1.34.1/2025-09-19/bin/linux/amd64/kubectl.sha256

(Optional) sha256sum -c kubectl.sha256

chmod +x ./kubectl

mkdir -p $HOME/bin && cp ./kubectl $HOME/bin/kubectl && export PATH=$HOME/bin:$PATH

echo 'export PATH=$HOME/bin:$PATH' >> ~/.bashrc


# Now Creating Eks Cluster 

eksctl --help for help

eksctl create cluster --name k8s-cluster --region ap-south-1 --nodegroup-name my-node --node-type t2.medium --node 2 --managed 

