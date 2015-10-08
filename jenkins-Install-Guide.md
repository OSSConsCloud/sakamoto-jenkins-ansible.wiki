yumアップグレード  
`$ yum -y upgrade`

jdkインストール  
`$ yum -y install java-1.7.0-openjdk java-1.7.0-openjdk-devel`

リポジトリの取得  
```
$ cd /etc/yum.repos.d/
$ curl -OL http://pkg.jenkins-ci.org/redhat/jenkins.repo
$ rpm --import http://pkg.jenkins-ci.org/redhat/jenkins-ci.org.key`
```

jenkinsインストール  
`$ yum -y install jenkins`

jenkins起動  
`$ service jenkins start`

gitインストール  
`$ yum -y install git`

jenkins-cli.jarダウンロード  
`$ wget http://localhost:8080/jnlpJars/jenkins-cli.jar`

plugin導入  
`$ java -jar jenkins-cli.jar -s http://localhost:8080 install-plugin git`

再起動  
`$ service jenkins restart`