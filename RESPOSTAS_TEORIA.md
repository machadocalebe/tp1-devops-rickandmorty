# Parte 1 — Avaliação Teórica: Docker e CI/CD

**1) O que realmente nasce quando executamos `docker build`?**
Quando executamos `docker build`, nasce uma **Imagem Docker** (e não um container).
* **Por que o build não cria um container:** O *build* é o processo de "cozinhar" a receita escrita no `Dockerfile`. Ele compila o ambiente, mas não o executa. Um container só nasce quando damos o comando `docker run` (ou `compose up`) usando essa imagem como base.
* **O que são camadas (layers):** Cada instrução no `Dockerfile` (como `RUN`, `COPY`, `ADD`) gera uma camada de arquivos apenas leitura. O Docker empilha essas camadas. Isso otimiza o armazenamento e o tempo de build, pois camadas inalteradas são reaproveitadas do cache.
* **O que significa "congelar decisões técnicas":** Significa que a imagem gerada é imutável. Versões do sistema operacional, bibliotecas, variáveis de ambiente e a versão do código-fonte ficam "congelados" naquele artefato. Isso garante que a aplicação rode exatamente da mesma forma em qualquer ambiente, eliminando o clássico problema de "na minha máquina funciona".

**2) Explique a diferença entre Imagem, Container, Volume e Rede Docker:**
* **Imagem:** É o molde ou "blueprint" estático e imutável que contém o código, bibliotecas e o sistema operacional necessário para rodar a aplicação.
* **Container:** É a instância em execução de uma Imagem. É o processo vivo, isolado do host, onde a aplicação realmente roda.
* **Volume:** É o mecanismo de persistência de dados. Como os containers são efêmeros (se forem destruídos, seus dados internos somem), o Volume armazena dados de forma segura no disco do host (HD), sobrevivendo ao ciclo de vida do container.
* **Rede Docker (Network):** É o ambiente virtual isolado que permite que containers se comuniquem entre si de forma segura usando nomes de serviço (DNS interno), sem precisar expor portas para o mundo externo (host).

**3) Por que scripts dentro de `/docker-entrypoint-initdb.d/` no Postgres oficial rodam apenas na primeira execução?**
O entrypoint oficial da imagem do PostgreSQL é programado para verificar se o diretório de dados (geralmente `/var/lib/postgresql/data`) está vazio.
Se estiver vazio (primeira execução), ele inicializa o banco e executa qualquer script `.sql` ou `.sh` mapeado na pasta `/docker-entrypoint-initdb.d/`.
Se o diretório já contiver arquivos, ele entende que o banco já existe e pula a inicialização para não sobrescrever os dados. É por isso que o uso de **Volumes** é essencial aqui: o volume persiste esse diretório de dados; logo, ao reiniciar o container, o Postgres vê os dados no volume e não roda os scripts de *init* novamente.

**4) Em um ambiente com dois containers (API + Banco), por que usar `localhost` na configuração da API normalmente falha?**
Porque a rede Docker possui um isolamento de namespace. Quando a aplicação dentro do container da API tenta acessar `localhost` (ou `127.0.0.1`), ela está apontando para o **próprio container da API**, e não para a máquina host nem para o container do banco de dados.
Para que a API se comunique com o banco na mesma rede Docker, ela deve utilizar o **nome do serviço** ou o nome do container do banco (ex: `jdbc:postgresql://postgres-db:5432/db`) que é resolvido automaticamente pelo DNS interno do Docker.