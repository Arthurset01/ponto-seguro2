# Ponto Seguro — Rede Anônima de Apoio Emocional

MVP acadêmico em Python + Flask, preparado para GitHub Codespaces.

## O que este projeto inclui

- Página inicial azul inspirada na referência visual enviada: marca Ponto Seguro, frase central, cartões “Sou Ouvinte” e “Sou Estudante” e faixa de características.
- Duas experiências de conversa: área do estudante e área do ouvinte, com textos adequados a cada papel.
- Identificador temporário aleatório (UUID). O sistema não pede nome, e-mail ou matrícula.
- Fila e pareamento automático entre um estudante e um ouvinte.
- Chat atualizado periodicamente entre navegadores/dispositivos diferentes.
- Verificação no servidor para que cada participante só acesse a sala à qual foi vinculado.
- Filtro demonstrativo de linguagem ofensiva.
- Detecção demonstrativa de frases críticas com alerta imediato ao remetente e indicação do CVV 188 e do chat em https://cvv.org.br.
- Mensagens criptografadas no banco SQLite usando Fernet. A chave é derivada de `SECRET_KEY`; mantenha a mesma chave para conseguir ler mensagens já gravadas.
- Encerramento da conversa apaga a sala e as mensagens relacionadas.
- Avaliação anônima e opcional, sem ligação com o conteúdo da conversa.
- Layout responsivo para computador e celular.
- Limpeza de filas e salas antigas com mais de 24 horas na inicialização.

## Criar um repositório novo

1. Baixe e extraia `ponto-seguro-novo-repositorio.zip`.
2. Crie um repositório vazio no GitHub, por exemplo `ponto-seguro`.
3. Envie **o conteúdo da pasta `ponto-seguro`** que foi extraída para a raiz do repositório. Não envie o ZIP fechado.
4. Faça o commit dos arquivos.
5. No GitHub, clique em **Code → Codespaces → Create codespace on main**.

A estrutura deve começar assim:

```text
ponto-seguro/
├── app.py
├── requirements.txt
├── README.md
├── .env.example
├── .gitignore
├── templates/
│   ├── base.html
│   ├── index.html
│   ├── espera.html
│   ├── chat_estudante.html
│   ├── chat_ouvinte.html
│   ├── avaliacao.html
│   └── erro.html
└── static/
    └── style.css
```

## Executar no Codespaces

No terminal, instale as dependências:

```bash
pip install -r requirements.txt
```

Configure uma chave secreta forte para a sessão e para a criptografia das mensagens. Gere uma chave aleatória:

```bash
python -c "import secrets; print(secrets.token_urlsafe(48))"
```

No Codespaces, abra **Settings → Secrets and variables → Codespaces**, crie um segredo chamado `SECRET_KEY` com o valor gerado e reinicie o Codespace. Para teste local, pode executar sem configurar a variável, mas o servidor avisará que está usando uma chave de desenvolvimento.

Depois execute:

```bash
python app.py
```

Abra a aba **Ports**, localize a porta `5000` e abra o endereço encaminhado.

## Como demonstrar em dois dispositivos

1. Abra o endereço da porta 5000 no primeiro dispositivo/navegador e escolha **Sou Estudante**.
2. Abra o mesmo endereço no segundo dispositivo/navegador e escolha **Sou Ouvinte**.
3. O primeiro participante aguardará na fila; quando o segundo entrar, o sistema cria uma sala.
4. Envie apenas mensagens fictícias durante a apresentação.
5. Teste o encerramento e a avaliação opcional.

Se testar em janela anônima, talvez seja necessário entrar na conta GitHub ou ajustar a visibilidade da porta encaminhada. Uma porta pública pode ser acessada por qualquer pessoa que tenha o link; use somente para demonstração controlada e retorne a visibilidade para privada depois.

## Testes recomendados

- A página inicial abre sem erro 500.
- Estudante e ouvinte entram em sessões/navegadores separados.
- O pareamento encaminha os dois para a mesma sala.
- Mensagens aparecem nos dois lados.
- Uma palavra ofensiva cadastrada é bloqueada.
- Uma frase de risco cadastrada aciona o alerta com CVV 188 e `cvv.org.br`.
- Um participante não consegue acessar outra sala alterando a URL.
- Encerrar remove a sala e o histórico.
- A avaliação é opcional.

## Privacidade, segurança e limites

- Não peça nem armazene nome, e-mail ou matrícula.
- O identificador temporário não torna a plataforma totalmente anônima. A hospedagem pode processar IP, cookies, logs e outros metadados técnicos.
- O conteúdo das mensagens é criptografado no SQLite. A tabela ainda contém metadados técnicos, como papel e horário.
- **Nunca troque `SECRET_KEY` enquanto houver mensagens que precisem ser lidas.** Uma chave diferente impede a descriptografia das mensagens anteriores.
- Configure `SECRET_KEY` como segredo no Codespaces; não publique a chave no GitHub.
- Em HTTPS, configure `COOKIE_SECURE=1` no ambiente. Em desenvolvimento local HTTP, deixe `COOKIE_SECURE=0`.
- O filtro de palavras e frases é simples: pode falhar ou interpretar incorretamente o contexto. Ele não é um sistema clínico nem substitui avaliação humana.
- O alerta CVV 188 é uma orientação de apoio, não um serviço de monitoramento de emergência.
- Antes de qualquer uso real, a instituição precisa definir supervisão, protocolo de proteção, tratamento de incidentes, política de retenção, revisão jurídica e testes de segurança.
- Este MVP não implementa criptografia ponta a ponta. O servidor precisa descriptografar as mensagens para mostrá-las aos participantes.

## Apresentação de 5 minutos (sugestão para 3 pessoas)

1. Pessoa 1 — 1 minuto: problema, objetivo e apresentação do Ponto Seguro.
2. Pessoa 2 — 2 minutos: demonstração em dois dispositivos, entrada de estudante/ouvinte, pareamento e chat.
3. Pessoa 3 — 2 minutos: moderação, alerta CVV 188, criptografia no banco, exclusão do histórico, avaliação e limitações.

Use somente dados e mensagens fictícias na demonstração.
