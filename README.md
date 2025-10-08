# AWS Cloud Foundations
Implementando minha primeira Stack AWS com CloudFormation

## O que é o AWS Cloud Foundations
AWS CloudFormation é um serviço que permite descrever e provisionar recursos da AWS de forma automatizada usando templates em JSON ou YAML. Com CloudFormation você:
- Define infraestrutura como código (IaC);
- Reaproveita templates quantas vezes quiser;
- Versiona templates no GitHub;
- Cria, atualiza e exclui stacks (conjuntos de recursos como EC2, RDS, S3, Lambda, VPC, etc).
Paga-se pelos recursos provisionados, não pelo template em si.

## Criando Stacks no AWS CloudFormation
<img width="394" height="487" alt="image" src="https://github.com/user-attachments/assets/baffdcf9-f894-4350-967f-f5bb46772fc0" />

Na estrutura acima, foi criado um template em JSON com informações sobre o recurso.
- AWS::S3::Bucket : 2 buckets para registros e backups;
- DeletionPolicy : Política que retem os dados do S3 buckets;
- AcessControl : Modo de acesso, neste caso é private;
- LifecycleConfiguration : Política de ciclo de vida, neste caso os arquivos serão removidos com mais de 15 ou 30 dias.

## Passo a Passo da Implementação
- Ao começar a criação de uma nova stack na AWS, é possível usar uma URL, fazer o uplod do seu arquivo ou sincronizar um repositório GitHub. Neste caso, utilizei o upload de arquivo.
<img width="1340" height="583" alt="image" src="https://github.com/user-attachments/assets/8d93e07a-3203-45b7-8a1c-fffb65db2661" />
Após escolher o arquivo, abriu algumas opções para configurar roles, polices e outros parâmetros.

- Após a criação, foi possível acessar as informações sobre a instância criado no caminho EC2 > Instâncias.
<img width="1872" height="921" alt="image" src="https://github.com/user-attachments/assets/b3742735-ae0b-4622-91d4-fcc3ddbf9b76" />

## YAML utilizado
`````
Description: Instalar Servidor Apache
Resources:
  MinhaInstancia:
    Type: AWS::EC2::Instance
    Properties:
      AvailabilityZone: us-east-1a
      ImageId: ami-04a81a99f5ec58529
      InstanceType: t2.micro
      Tags:
        - Key: Name
          Value: Webserver
      UserData:
        Fn::Base64: !Sub |
          #!/bin/bash -xe
          yum install -y httpd
          systemctl start httpd
          systemctl enable httpd
          echo "<h1>Ola AWS FOUNDATIONS do $(hostname -f)</h1>" > /var/www/html/index.html
`````
