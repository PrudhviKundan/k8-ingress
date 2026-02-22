#Ingress Controller  - To provide internet access to EKS cluster

#Installation setup url - https://kubernetes-sigs.github.io/aws-load-balancer-controller/latest/deploy/installation/
------------
#provider setup due to external component not belongs to aws

eksctl utils associate-iam-oidc-provider \
    --region us-east-1 \
    --cluster expense \
    --approve

-------------

------------
#policy setup

curl -o iam-policy.json https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/v3.0.0/docs/install/iam_policy.json
------------

-------------
#IAM Policy setup  - AWSLoadBalancerControllerIAMPolicy

aws iam create-policy \
    --policy-name AWSLoadBalancerControllerIAMPolicy \
    --policy-document file://iam-policy.json

-----------------

-------------
#IAM ROLE

eksctl create iamserviceaccount \
--cluster=expense\
--namespace=kube-system \
--name=aws-load-balancer-controller \
--attach-policy-arn=arn:aws:iam::<AWS_ACCOUNT_ID>:policy/AWSLoadBalancerControllerIAMPolicy \
--override-existing-serviceaccounts \
--region us-east-1 \
--approve

-----------------

# Drivers Installation
EKS Chart to HELM in Ubuntu
helm repo add eks https://aws.github.io/eks-charts

helm install aws-load-balancer-controller eks/aws-load-balancer-controller -n kube-system --set clusterName=expense --set serviceAccount.create=false --set serviceAccount.name=aws-load-balancer-controller




