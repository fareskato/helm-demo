# HELM

- Search for repo: helm search hub repo_name: for example: helm search hub wordpress
- Add repository: helm repo add bitnami https://charts.bitnami.com/bitnami
- Install Char: helm install my-wordpress bitnami/wordpress --version 26.0.0

## Chart Basics

- in this example the ***chart_dir*** **is the folder where all chart manifest files**
- 1- helm template chart_dir
- 2- helm lint chart_dir
- 3- helm install ***local-nginx*** chart_dir: where local-nginx is the name of the release
- 4- helm package chart_dir
- delete a release: h delete release_name -n the_name_space(if not default)
