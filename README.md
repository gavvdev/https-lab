@'
# HTTPS com OpenSSL e Nginx

Aluna: Gabriela Pires (Aponti Academy, Trilha de DevOps)

Servidor Nginx em Docker com HTTPS por certificado autoassinado e redirecionamento de HTTP para HTTPS.

## Como executar

Na raiz do projeto, gere o certificado e suba o container:

```powershell
New-Item -ItemType Directory -Force -Path .\certs
docker run --rm --mount "type=bind,source=$((Get-Location).Path)\certs,target=/certs" alpine:3.22 sh -c 'apk add --no-cache openssl && openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /certs/server.key -out /certs/server.crt -subj "/CN=localhost" -addext "subjectAltName=DNS:localhost,IP:127.0.0.1"'
docker compose up -d --build
docker compose ps
docker compose logs nginx
```

## Testes

```powershell
curl.exe -I http://localhost:8080
curl.exe -k https://localhost:4433
docker run --rm --mount "type=bind,source=$((Get-Location).Path)\certs,target=/certs,readonly" alpine:3.22 sh -c 'apk add --no-cache openssl >/dev/null && openssl x509 -in /certs/server.crt -noout -subject -issuer -dates -ext subjectAltName'
docker run --rm alpine:3.22 sh -c 'apk add --no-cache openssl >/dev/null && openssl s_client -connect host.docker.internal:4433 -servername localhost </dev/null'
```

Para encerrar: `docker compose down`

## Evidências

![HTTPS](evidencias/01-https.png)
![Redirecionamento](evidencias/02-redirecionamento.png)
![Certificado](evidencias/03-certificado.png)

## Questões

**1. Diferença entre HTTP e HTTPS:** o HTTP não criptografa os dados (porta 80). O HTTPS usa TLS (porta 443), protege a confidencialidade e a integridade e autentica o servidor.

**2. Função da chave privada e do certificado:** o certificado é público, identifica o servidor e contém a chave pública. A chave privada fica só no servidor e prova que ele é o dono do certificado.

**3. Certificado autoassinado:** é assinado com a própria chave, e não por uma Autoridade Certificadora. Por isso o emissor e o titular são iguais.

**4. Motivo do alerta no navegador:** o certificado não está ligado a uma CA confiável. A conexão é criptografada, mas a identidade do servidor não pode ser confirmada.

**5. Criptografar x validar identidade:** criptografar impede a leitura dos dados em trânsito. Validar garante que o outro lado é o servidor esperado, e não um impostor.

**6. Papel da CA:** verifica o controle sobre o nome e assina o certificado. Os sistemas confiam nas CAs raiz, que sustentam a cadeia de confiança.

**7. Por que não publicar a chave privada:** quem a tiver pode se passar pelo servidor. Ela também fica no histórico do Git, então uma chave exposta deve ser substituída.
'@ | Set-Content README.md -Encoding UTF8