# Olá! Eu sou o Neto. 👋

[![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:ssneto88@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0id2hpdGUiIGQ9Ik00Ljk4IDMuNWEyLjUgMi41IDAgMSAxIDAgNSAyLjUgMi41IDAgMCAxIDAtNXpNMyA5aDR2MTJIM3pNOSA5aDMuOHYxLjdoLjA1Yy41My0xIDEuODQtMi4wNSAzLjc5LTIuMDUgNC4wNSAwIDQuOCAyLjY3IDQuOCA2LjEzVjIxaC00di01LjZjMC0xLjM0LS4wMy0zLjA2LTEuODYtMy4wNi0xLjg3IDAtMi4xNSAxLjQ2LTIuMTUgMi45NlYyMUg5eiIvPjwvc3ZnPg%3D%3D)](https://www.linkedin.com/in/ssneto)
[![Site](https://img.shields.io/badge/Site-oinconquistado.github.io-242424?style=for-the-badge&logo=googlechrome&logoColor=white)](https://oinconquistado.github.io/)
[![Currículo](https://img.shields.io/badge/Curr%C3%ADculo-PDF-242424?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyIiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiPjxwYXRoIGQ9Ik0xNCAzdjRhMSAxIDAgMCAwIDEgMWg0Ii8%2BPHBhdGggZD0iTTE3IDIxaC0xMGEyIDIgMCAwIDEgLTIgLTJ2LTE0YTIgMiAwIDAgMSAyIC0yaDdsNSA1djExYTIgMiAwIDAgMSAtMiAyeiIvPjxwYXRoIGQ9Ik0xMiAxN3YtNiIvPjxwYXRoIGQ9Ik05LjUgMTQuNWwyLjUgMi41bDIuNSAtMi41Ii8%2BPC9zdmc%2B)](https://oinconquistado.github.io/assets/cv/curriculo-sebastiao-neto.pdf)

Desenvolvedor full stack há mais de 5 anos, construindo e sustentando sistemas em produção. No back-end trabalho principalmente com **Node.js/TypeScript** e **Go**, com **Java + Spring Boot** como segunda base. No front uso **React** e **SolidJS**, e no mobile, **Flutter**.

Gosto da parte do sistema que não pode cair: pagamento, dado que precisa estar certo, serviço que tem que responder.

## O que eu construo

- **Pagamentos resilientes**: integração com múltiplos gateways (Cielo, Santander, ASAAS), com circuit breaker e fallback entre provedores. Se um gateway cai, a venda segue por outro caminho em vez de travar.
- **IA com RAG**: pipeline completo de ingestão e chunking de documentos, embeddings, banco vetorial e recuperação semântica, para que LLMs respondam com o contexto certo. Inclui prompt engineering e avaliação da qualidade das respostas.
- **Produtos completos, do back ao mobile**: API em Go, web em SolidJS e app em Flutter publicado na Play Store e na App Store. Geolocalização em tempo real, chat no app, entrega de arquivos e carteira com saque via PIX.
- **Geoprocessamento**: mapas interativos com Leaflet e JavaScript orientado a objetos.
- **Dados sob carga**: modelagem, otimização de queries e ataque a gargalos de performance em MySQL com grandes volumes.

## Portfólio

### CEP Circuit Breaker

[![CEP Circuit Breaker: o OpenCEP está fora do ar com o circuito aberto, a busca pula o provedor sem tocar a rede e o ViaCEP responde pelo failover](./assets/cep-circuit-breaker.png)](https://cep-circuit-breaker.vercel.app)

Como implementar o fallback de uma busca de CEP com **circuit breaker**. Três APIs públicas (OpenCEP, ViaCEP e BrasilAPI) fazem o papel de qualquer dependência externa: você derruba um provedor, vê o circuito abrir depois de falhas seguidas, a busca pular quem está fora sem tocar a rede e o próximo provedor responder pelo failover. Timeout, cota local e limite do servidor também podem ser ligados e desligados, com log de cada decisão. Roda inteiro no navegador.

**[Ver a demo](https://cep-circuit-breaker.vercel.app)** · [Código](https://github.com/oinconquistado/cep-circuit-breaker)

### rag-bench

[![Uma pergunta sobre o Código de Defesa do Consumidor respondida no playground com um modelo local, a nota do juiz e os trechos recuperados](./assets/rag-bench-demo.gif)](https://github.com/oinconquistado/rag-bench)

Uma régua para RAG. Não basta o chatbot responder: é preciso provar com número que a resposta veio do documento, que o trecho certo foi recuperado e qual configuração de chunking e top-k funciona melhor, sempre com intervalo de confiança.

O ciclo completo, da ingestão à resposta citada: chunking com offsets verificado por teste de propriedade, embeddings locais (e5 multilíngue), **PostgreSQL + pgvector** com HNSW e geração com citação e abstenção. A avaliação mede recuperação sem modelo nenhum (por sobreposição de offsets), usa juízes LLM com saída validada por Pydantic, IC de 95% por bootstrap, comparação pareada que declara empate técnico quando é empate, e valida o próprio juiz contra rótulos humanos cegos (κ de Cohen). Roda com modelos locais no Ollama, sem chave, ou com qualquer API compatível com OpenAI. **Python**, **FastAPI**, mypy strict e Docker Compose.

<a href="https://github.com/oinconquistado/rag-bench">
  <img src="./assets/rag-bench-playground-light.png" width="400" alt="Playground no tema claro: a resposta sobre o direito de arrependimento cita o art. 49">
  <img src="./assets/rag-bench-playground-dark.png" width="400" alt="O mesmo playground no tema escuro">
</a>

**[Código](https://github.com/oinconquistado/rag-bench)**

### Aerovision Dronee

Marketplace que conecta clientes a pilotos de drone, fotógrafos e videomakers. Produto completo em produção: API em Go, site em SolidJS e app em Flutter publicado nas duas lojas.

[![Site](https://img.shields.io/badge/Site-aerovisiondronee.com.br-0A66C2?style=for-the-badge&logo=googlechrome&logoColor=white)](https://www.aerovisiondronee.com.br)
[![App Store](https://img.shields.io/badge/App%20Store-iOS-000000?style=for-the-badge&logo=apple&logoColor=white)](https://apps.apple.com/br/app/aerovision-dronee/id6804424313)
[![Google Play](https://img.shields.io/badge/Google%20Play-Android-414141?style=for-the-badge&logo=googleplay&logoColor=white)](https://play.google.com/store/apps/details?id=br.aerovision.dronee)

[![Site do Aerovision Dronee: contrate pilotos de drone, fotógrafos e videomakers em minutos](./assets/aerovision-site.jpg)](https://www.aerovisiondronee.com.br)

**App iOS**

<a href="https://apps.apple.com/br/app/aerovision-dronee/id6804424313">
  <img src="./assets/aerovision-ios-1.jpg" width="190" alt="Início: escolha do local do serviço no mapa">
  <img src="./assets/aerovision-ios-2.jpg" width="190" alt="Escolha do tipo de profissional: piloto de drone, fotógrafo ou filmmaker">
  <img src="./assets/aerovision-ios-3.jpg" width="190" alt="Escolha da duração com preço por hora">
  <img src="./assets/aerovision-ios-4.jpg" width="190" alt="Histórico de pedidos">
</a>

**App Android**

<a href="https://play.google.com/store/apps/details?id=br.aerovision.dronee">
  <img src="./assets/aerovision-android-1.jpg" width="190" alt="Início: confirmação do local do serviço no mapa">
  <img src="./assets/aerovision-android-2.jpg" width="190" alt="Procurando parceiro perto do local do serviço">
  <img src="./assets/aerovision-android-3.jpg" width="190" alt="Conversas com os profissionais">
</a>

## Stack

### Back-end

![Go](https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=for-the-badge&logo=nodedotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![Deno](https://img.shields.io/badge/Deno-000000?style=for-the-badge&logo=deno&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)
![Tomcat](https://img.shields.io/badge/Tomcat-F8DC75?style=for-the-badge&logo=apachetomcat&logoColor=black)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)

### Front-end e mobile

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![SolidJS](https://img.shields.io/badge/SolidJS-2C4F7C?style=for-the-badge&logo=solid&logoColor=white)
![React Native](https://img.shields.io/badge/React%20Native-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Angular](https://img.shields.io/badge/Angular-DD0031?style=for-the-badge&logo=angular&logoColor=white)
![Vue.js](https://img.shields.io/badge/Vue.js-4FC08D?style=for-the-badge&logo=vuedotjs&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Redux](https://img.shields.io/badge/Redux-764ABC?style=for-the-badge&logo=redux&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css&logoColor=white)
![Leaflet](https://img.shields.io/badge/Leaflet-199900?style=for-the-badge&logo=leaflet&logoColor=white)
![Figma](https://img.shields.io/badge/Figma-F24E1E?style=for-the-badge&logo=figma&logoColor=white)

### Dados e nuvem

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=for-the-badge)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Azure DevOps](https://img.shields.io/badge/Azure%20DevOps-0078D7?style=for-the-badge)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

### IA e automação

![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=for-the-badge)
![Anthropic](https://img.shields.io/badge/Anthropic-191919?style=for-the-badge&logo=anthropic&logoColor=white)
![Claude Code](https://img.shields.io/badge/Claude%20Code-D97757?style=for-the-badge&logo=claude&logoColor=white)
![Cursor](https://img.shields.io/badge/Cursor-000000?style=for-the-badge&logo=cursor&logoColor=white)
![GitHub Copilot](https://img.shields.io/badge/GitHub%20Copilot-000000?style=for-the-badge&logo=githubcopilot&logoColor=white)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![Zapier](https://img.shields.io/badge/Zapier-FF4F00?style=for-the-badge&logo=zapier&logoColor=white)
![Make](https://img.shields.io/badge/Make-6D00CC?style=for-the-badge&logo=make&logoColor=white)
![Selenium](https://img.shields.io/badge/Selenium-43B02A?style=for-the-badge&logo=selenium&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)

### Estudando agora

![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Google Cloud](https://img.shields.io/badge/Google%20Cloud-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)
![Quarkus](https://img.shields.io/badge/Quarkus-4695EB?style=for-the-badge&logo=quarkus&logoColor=white)

## Como eu trabalho

- Microsserviços e sistemas distribuídos, com observabilidade estruturada e health checks.
- Testes unitários e de integração, CI/CD que publica sem derrubar o que já está no ar.
- Investigação de causa raiz em vez de remendo, e code review como hábito.
- Scrum e Kanban, refinamento com Product Owners e mentoria de devs mais novos.
