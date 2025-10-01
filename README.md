# Projeto DIO: Automatizando Tarefas com Lambda e S3

## 📝 Sobre o Projeto
Esse projeto foi feito por mim como parte do desafio da DIO para colocar em prática o que aprendi sobre **Lambda Functions** e **Amazon S3**. O objetivo principal foi criar uma automação que conecta funções Lambda com buckets do S3, testando triggers, processando arquivos e entendendo como essas ferramentas da AWS funcionam juntas.

---

## 🎯 Meus Objetivos de Aprendizagem
Durante o projeto, eu queria:  

- Aplicar de forma prática os conceitos de Lambda e S3 que aprendi nas aulas.  
- Documentar todo o processo, para servir como referência futura.  
- Aprender a organizar meu trabalho no GitHub de forma clara e profissional.  

---

## 🛠 Tecnologias que Usei
- **AWS Lambda** – para criar funções serverless.  
- **Amazon S3** – para armazenar e manipular arquivos.  
- **AWS CloudFormation** – para automatizar a criação de recursos.  
- **Git & GitHub** – versionamento e organização do projeto.  
- **Markdown** – documentação clara e estruturada.  

---

## ⚙️ Como eu implementei
1. **Preparação do ambiente**
   - Configurei minha conta na AWS e o AWS CLI local.  

2. **Criação do bucket S3**
   - Criei um bucket com permissões básicas para testar a integração com a Lambda.  

3. **Criação da Lambda Function**
   - Desenvolvi a função para processar arquivos enviados para o bucket S3.  
   - Testei a função diretamente na AWS usando eventos de teste.  

4. **Integração Lambda + S3**
   - Configurei o bucket S3 para disparar a Lambda sempre que um novo arquivo fosse enviado.  
   - Usei o CloudWatch para conferir se a função estava rodando corretamente.  

5. **Automatização com CloudFormation**
   - Criei um template para automatizar a criação do bucket, da Lambda Function e das permissões.  
   - Deploy feito via AWS Console e AWS CLI.  

6. **Testes**
   - Subi arquivos de teste e validei que a Lambda processava tudo como esperado.  
   - Ajustei pequenas permissões e detalhes na função até tudo funcionar perfeitamente.  

---

## 💡 O que eu aprendi
- A importância das permissões corretas (IAM) para que Lambda e S3 funcionem juntos.  
- Como automatizar tarefas usando triggers do S3.  
- Como o CloudFormation facilita o deploy de recursos na AWS.  
- A importância de documentar passo a passo, pois ajuda muito na hora de revisar ou ensinar alguém.  

---

## ✅ Conclusão
Esse projeto me ajudou a consolidar meu conhecimento em **serverless e automação na AWS**, mostrando na prática como Lambda e S3 podem trabalhar juntos. Além disso, documentar tudo no GitHub me deixou mais organizada e confiante para futuros projetos.  

---


## 📌 Referências
- [AWS Lambda Documentation](https://docs.aws.amazon.com/lambda/)  
- [Amazon S3 Documentation](https://docs.aws.amazon.com/s3/)  
- [CloudFormation Documentation](https://docs.aws.amazon.com/cloudformation/)  
- Material de apoio da DIO sobre Lambda e S3 



