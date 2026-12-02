# Temakeria — Gastronomia Japonesa

Landing page responsiva da Temakeria, com paleta azul-marinho e dourado.

## Site

Endereço esperado após a publicação do GitHub Pages:
https://fernandohsmarques04.github.io/temakeria-/

O workflow `.github/workflows/pages.yml` prepara a implantação automaticamente a cada push em `main`. Consulte **Actions** para verificar se o deploy foi concluído. Caso necessário, entre em **Settings > Pages > Build and deployment** e selecione **GitHub Actions**.

## Fotografias originais

Para que o site exiba as fotos originais, envie a pasta `assets/` do pacote entregue no ChatGPT para a raiz deste repositório, mantendo os nomes:

- combinado-chef.webp
- combinado-tradicional.webp
- poke-camarao.webp
- sushi-copo.webp
- especiais.webp
- poke-salmao.webp
- niguiris.webp
- chef.webp
- logo.webp

Até os arquivos serem enviados, o site utiliza imagens externas ilustrativas como substitutas e não deve ser apresentado como versão final com fotos originais.

## Dados comerciais

Instagram, WhatsApp, horários, endereço completo, preços e ingredientes específicos precisam ser confirmados antes da divulgação final.

## Cardápio e painel no PC

A página institucional continua em `index.html`. O servidor local abre o
cardápio em `/cardapio` e também oferece a página institucional em
`/institucional`. O painel permite cadastrar e editar categorias e produtos,
enviar ou remover fotos, definir preços e controlar a presença no cardápio.
Ocultar uma categoria retira todos os seus produtos da página pública.

### Instalação no Windows

1. Instale o Python 3.11 ou mais recente com o comando `py` habilitado.
2. Extraia o ZIP. Se estiver mudando de computador, encerre o servidor antigo
   e copie a pasta `data/` para a pasta extraída antes de iniciar.
3. Dê dois cliques em `Iniciar-Temakeria.cmd`. Na primeira execução, o
   iniciador baixa as dependências e pede uma senha para o painel. Se você
   copiou a pasta `data/`, use a senha que já cadastrou.
4. O painel abre no navegador. Mantenha a janela do iniciador aberta enquanto
   o cardápio estiver em uso.

Para instalar manualmente, rode os comandos abaixo no PowerShell, na pasta
do projeto:

```powershell
py -3 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m temakeria init-admin
.\.venv\Scripts\python.exe -m temakeria serve
```

No Linux ou macOS, use `python3 -m venv .venv` e substitua
`.\.venv\Scripts\python.exe` por `.venv/bin/python` nos demais comandos.

- Painel no PC em <http://127.0.0.1:8081/admin>.
- Cardápio no PC em <http://127.0.0.1:8080/cardapio>.
- Para trocar a senha, pare o servidor com Ctrl+C, rode `init-admin` e
  inicie o servidor novamente. Isso encerra as sessões anteriores.

A primeira inicialização importa as categorias, os nomes e as fotos da
galeria. A **Surpresa do Cheff** vem com o valor inicial de **R$ 150,00** já
divulgado na página institucional. Os demais pratos entram como
indisponíveis e sem preço. Confira o catálogo no painel antes de imprimir o QR.

### Iniciar ao entrar no Windows

Depois de configurar a senha, abra `Ativar-Inicio-Automatico.cmd` na pasta
definitiva do projeto. Na próxima vez que o Igor entrar na mesma conta do
Windows, o sistema será iniciado em uma janela minimizada. Para abrir o
painel, acesse <http://127.0.0.1:8081/admin>. Mensagens da inicialização ficam
em `data/inicio-automatico.log`.

Para desligar a inicialização automática, pressione Win+R, digite
`shell:startup` e exclua o atalho **Temakeria**. Se mover a pasta do projeto,
abra novamente `Ativar-Inicio-Automatico.cmd` no novo local para atualizar o
atalho. Mantenha o PC ligado durante o atendimento.

### Fazer backup e restaurar

Abra `Fazer-Backup.cmd` para criar uma cópia datada do SQLite na pasta
`backups/`. O cardápio pode continuar em uso durante a cópia. O arquivo
inclui categorias, produtos, fotos enviadas, preços, disponibilidade e a
credencial do painel. Guarde uma cópia em outro disco ou numa pasta privada.

1. Para restaurar, pare o sistema com Ctrl+C na janela **Temakeria do Igor**.
2. Mova a pasta `data/` atual para dentro de `backups/` e dê a ela um nome
   como `data-anterior`, para poder voltar atrás.
3. Crie uma nova pasta `data/`, copie o arquivo de backup escolhido para
   dentro dela e renomeie a cópia para `temakeria.sqlite3`.
4. Abra `Iniciar-Temakeria.cmd` e entre com a senha usada quando o backup
   foi criado.

Ao trocar de computador, você pode restaurar por esse procedimento ou copiar
a pasta `data/` inteira com o servidor parado. O endereço do QR está no
arquivo separado `endereco-cardapio.txt`. Se for um IP da rede local, use o
IP do PC novo.

### Acesso pelo Wi-Fi

1. Com o PC ligado à rede do restaurante, rode `ipconfig` e identifique o
   endereço IPv4 do adaptador conectado. Reserve esse endereço no roteador
   se for imprimir um QR para uso na rede local.
2. Libere a porta TCP **8080** no Firewall do Windows para o perfil privado e a
   rede local. Se a rede de visitantes isolar os dispositivos do PC, use o
   endereço público descrito abaixo.
3. Na pasta do projeto, crie um arquivo de texto chamado
   `endereco-cardapio.txt` e coloque o endereço real do PC na primeira linha.
   Exemplo para `192.168.1.50`: `http://192.168.1.50:8080/cardapio`.
   Salve e abra novamente `Iniciar-Temakeria.cmd`.

4. No painel, baixe o QR Code. Escaneie com um celular conectado ao Wi-Fi.

### Um QR para Wi-Fi e dados móveis

Use um endereço público HTTPS estável ligado ao PC por um túnel. Com um
Cloudflare Tunnel nomeado, por exemplo, instale o `cloudflared` no PC,
crie o túnel no painel da Cloudflare e associe um hostname de um domínio
gerenciado nessa conta. Configure o serviço de origem como
`http://127.0.0.1:8080`. Essa porta serve somente o cardápio, as fotos e a
página institucional. O painel atende exclusivamente em `127.0.0.1:8081`.

Com o túnel ativo, salve o endereço HTTPS real em `endereco-cardapio.txt`
e abra novamente `Iniciar-Temakeria.cmd`. O argumento `serve --menu-url`
também permite especificar o endereço em uma inicialização pelo terminal.

O painel gera o PNG com a URL completa do cardápio. Para imprimir um único
QR, teste esse endereço em um celular no Wi-Fi e depois com o Wi-Fi desligado.
O banco permanece no PC. GitHub Pages e Netlify continuam servindo a página
institucional estática e não executam o servidor local.
