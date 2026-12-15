# DIO---Ransomware-Keylogger-Simulados
Esse é um projeto exigido pela plataforma da DIO que envolve criar um Ransomware e um Kaylogger que envie os dados registrados por email, ambos feitos a fim de aprendizado

- **Malware** (`Malware/ransoware.py` + `Malware/descriptografar.py`): simulação de ransomware — criptografa os arquivos de uma pasta com a biblioteca `cryptography` (Fernet), escreve uma "mensagem de resgate" e, com a chave certa, descriptografa tudo de volta
- **Keylogger** (`Keylogger/keylogger.py` + `Keylogger/keylogger_email.py`): registra as teclas digitadas em qualquer janela do sistema, grava em um arquivo de texto (`keylog.txt`) e, na variante com e-mail, envia o texto acumulado por SMTP (Gmail) a cada 60 segundos

O keylogger usa duas estratégias de captura de teclado: a biblioteca **pynput** (via servidor gráfico X11) e o **evdev** (leitura direta dos dispositivos em `/dev/input`), esta última necessária porque o sistema roda **Wayland**, e teclas digitadas em janelas Wayland nem sempre chegam ao X11.

## Ransomware: ransoware.py e descriptografar.py

Pasta: `~/CAMINHO/Malware`

A ideia é reproduzir o comportamento de um **ransomware**: o `ransoware.py` "sequestra" os arquivos de uma pasta (`test_files/`) criptografando-os com a biblioteca `cryptography` (algoritmo Fernet) e deixando uma mensagem de resgate; o `descriptografar.py` usa a chave gerada (`chave.key`) para devolver tudo ao normal.

### 1. Como funciona o ransoware.py

Funções:

- `gerar_chave()` — gera uma chave Fernet aleatória e salva em `chave.key` (sem a chave, nada é recuperável)
- `carregar_chave()` — lê a chave salva em `chave.key`
- `criptografar_arquivo(caminho, chave)` — lê o arquivo, criptografa o conteúdo e escreve por cima (o arquivo vira um token `gAAAAA...` ilegível)
- `encontrar_arquivos(diretorio)` — percorre a pasta `test_files/` (e subpastas) com `os.walk`, montando a lista de arquivos a criptografar (pula a própria chave e o script)
- `criar_mensagem_resgate()` — grava o `mensagem_resgate.txt` (o "resgate": envie 1 Bitcoin...)
- `main()` — orquestra tudo: gera a chave, criptografa **cada arquivo duas vezes** (duas camadas Fernet, simulando "rodadas" do ransomware) e cria a mensagem de resgate

### 2. Executando o ransomware
input
```bash
cd ~/CAMINHO/Malware
python3 ransoware.py
```
observado:
```text
Todos os arquivos foram criptografados. Verifique a mensagem de resgate.
```
- os arquivos de `test_files/` ficam ilegíveis:
```text
gAAAAABrHvB2wk5f4h6ZW4ATjrHKUJre3PIQkZGnTNy3DkmqNqDl_CodoP5Y...
```
- e o `mensagem_resgate.txt` aparece na pasta

### 3. Descriptografando com descriptografar.py

Funções:

- `carregar_chave()` — igual ao do ransomware: lê a `chave.key`
- `descriptografar_arquivo(caminho, chave)` — descriptografa o arquivo; como o ransomware criptografa duas vezes, ele desempacota **todas as camadas** num laço `while`, parando quando o Fernet devolve `InvalidToken` (sinal de que não há mais camada)
- `encontrar_arquivos(diretorio)` — mesma varredura da pasta `test_files/`
- `main()` — carrega a chave e descriptografa todos os arquivos

input
```bash
python3 descriptografar.py
```
observado:
```text
Todos os arquivos foram descriptografados.
```
- o conteúdo volta ao original (ex.: `dados.txt` → `dados secretos`)

### Observações e ajustes úteis

- **Rode o `descriptografar.py` antes de rodar o `ransoware.py` de novo**: cada execução do ransomware gera uma chave NOVA (sobrescrevendo a `chave.key`); se criptografar sem descriptografar antes, as camadas antigas ficam "trancadas" com a chave anterior
- **Bug corrigido**: o `if __name__ == "__main__":` estava indentado *dentro* do `main()` — o script rodava sem fazer nada (e chamaria a si mesmo em loop). Desindentado para o nível do módulo
- O nome do arquivo tem um typo (`ransoware.py` em vez de `ransomware.py`), e a lista de pulos dentro de `encontrar_arquivos` referencia `"ransomware.py"` — na prática não afeta nada, pois o script não fica dentro da `test_files/`
- Requer a biblioteca `cryptography` instalada (`pip install cryptography`)

## Pré-requisito (keylogger): permissão de acesso ao teclado

### 1. Verificar se o usuário está no grupo `input`
input
```bash
id
```
observado (sem o grupo `input`, o evdev não consegue ler `/dev/input`):
```text
gid=1000(usuário) groups=1000(usuário),4(adm),27(sudo),...,994(input)
```

### 2. Adicionar o usuário ao grupo `input` (feito uma única vez)
input
```bash
sudo usermod -aG input $USER
```
- depois é preciso **logar de novo** (ou rodar `newgrp input` no terminal) para o grupo valer na sessão

## keylogger.py

### 1. Como executar
input
```bash
cd ~/CAMINHO/Keylogger
python3 keylogger.py
```
observado (modo evdev, com o grupo `input` ativo):
```text
[evdev] escutando 4 dispositivo(s) — Ctrl+C ou Esc para parar
```
- caso o grupo `input` ainda não valha, o programa avisa e cai no modo reserva:
```text
evdev indisponível (nenhum teclado legível em /dev/input) — usando fallback pynput
[pynput/X11] escutando — Ctrl+C ou Esc para parar
```

### 2. O que o programa faz
- fica escutando o teclado **globalmente** (em qualquer janela: VS Code, Firefox, terminal...)
- grava cada tecla no arquivo `keylog.txt`, na mesma pasta do programa
- o arquivo é **apagado e recriado a cada execução** (modo `"w"` no `open`)
- para parar: **Ctrl+C** (no terminal) ou **Esc** (em qualquer janela)

digitação de exemplo -> observado no keylog.txt:
```text
Ola mundo! teste de keylogger [Key.backspace][Key.backspace]
[Key.up][Key.left]
```
- letras, números e acentos do layout ABNT2 são gravados como texto
- espaço vira `" "`, enter vira quebra de linha
- teclas especiais viram algo como `[Key.up]`, `[Key.backspace]`, `[KEY_F1]`
- **não** são gravados: Ctrl, Shift, Alt, Caps Lock, Num Lock, Tab, Super e cliques do mouse

### 3. As funções do programa
- `_carregar_nomes()` — monta a tabela que traduz o código interno de cada tecla pelo nome (ex.: código 67 → `KEY_F1`), usada para dar nome às teclas especiais
- `_char_ev(code, shifted)` — descobre qual caractere uma tecla produz usando o layout do teclado (ABNT2); com Shift, devolve maiúscula/acento (Shift+2 → `@`); devolve `None` para teclas que não são caractere (setas, F1...)
- `rodar_evdev(arquivo)` — modo principal: lista os dispositivos de teclado em `/dev/input` (ignorando mouses), fica em loop ouvindo todos ao mesmo tempo (`select.select`) e chama o `processar()` a cada tecla
- `processar(ev, d)` — decide o que fazer com cada tecla: soltar tecla desliga as flags de Ctrl/Shift; ESC e Ctrl+C encerram o programa; caracteres são gravados; teclas especiais viram `[Key.xxx]`; modificadores e cliques de mouse são ignorados; há também um filtro que grava tecla duplicada (mesma tecla vinda de dois dispositivos em menos de 0,04s) uma única vez
- `rodar_pynput(arquivo)` — modo reserva com a biblioteca pynput (X11), mesma lógica do `processar()`, só que com os objetos do pynput (`key.char`, `keyboard.Key.space` etc.)
- bloco principal (`if __name__ == "__main__"`) — abre o `keylog.txt`, tenta o evdev e, se der erro de permissão, cai para o pynput; no final fecha o arquivo

### Observações e ajustes úteis
- **Acumular histórico**: trocar o `"w"` por `"a"` no `open()` do bloco principal, para o arquivo crescer a cada execução em vez de ser recriado
- **Abrir sem terminal**: o arquivo `keylogger.desktop` (instalado em `~/.local/share/applications/`) cria um "Keylogger" no menu de aplicativos do KDE — o equivalente ao `.pyw` do Windows
- **Iniciar com o sistema**: o mesmo `.desktop` está em `~/.config/autostart/`, então o keylogger liga sozinho a cada login; para tirar, apagar esse arquivo
- **Pausar sem terminal**: Esc funciona em qualquer janela; alternativa: `pkill -f keylogger.py`

## keylogger_email.py

### 1. Configuração
No topo do arquivo:
```python
EMAIL_ORIGEM  = "exemplo@gmail.com"
EMAIL_DESTINO = "exemplo@gmail.com"
SENHA_EMAIL   = "xxxx xxxx xxxx xxxx"
```
- a senha **não é a senha normal da conta**: é a "senha de app" do Gmail (16 letras em 4 grupos), gerada em *myaccount.google.com → Segurança → Senhas de aplicativos*
- o Gmail exige senha de app para envio por SMTP

### 2. Como executar
input
```bash
cd ~/CAMINHO/Keylogger
python3 keylogger_email.py
```
observado (ao enviar com sucesso):
```text
Email enviado (N caracteres)
```
- em caso de erro (sem internet, senha errada...):
```text
Erro ao enviar email: <motivo>
```
- para parar: **Ctrl+C** (no terminal) ou **Esc** (em qualquer janela)

### 3. O que o programa faz
- acumula o que for digitado em uma variável global `log`
- a cada **60 segundos**, se houver texto novo, monta um e-mail (assunto "Log do Keylogger"), conecta no Gmail via SMTP (porta 587, com `starttls`), envia e **limpa** o `log` para não repetir texto
- letras/números/acentos entram no texto; espaço vira `" "`; enter vira quebra de linha; setas, F1 etc. são ignorados

### 4. As funções do programa
- `enviar_email()` — monta a mensagem (`MIMEText`), conecta em `smtp.gmail.com:587`, ativa criptografia (`starttls`), faz login, envia, encerra a conexão e zera o `log`; ao final agenda a si mesma para rodar de novo em 60s (`Timer(60, enviar_email)`), criando o ciclo
- `on_press(key)` — chamada a cada tecla pressionada: Esc encerra o programa; caractere/dígito é somado ao `log`; espaço e enter viram `" "` e `"\n"`; demais teclas são ignoradas
- bloco principal — cria o `Listener` do teclado, dispara o primeiro `enviar_email()` (que já agenda os próximos) e fica escutando até ser encerrado

### Observações e ajustes úteis
- o texto digitado só vai por e-mail no **próximo ciclo**: para mudar o intervalo, alterar o `60` em `Timer(60, enviar_email)`
- este script usa **pynput** (X11); se algumas letras faltarem nos e-mails (janelas Wayland), dá para adaptá-lo para o modo evdev do `keylogger.py`

## Remidiação e Concientização

Para proteger dispositivos e dados contra ameaças como ransomwares e keyloggers, é essencial adotar uma postura preventiva baseada em múltiplas camadas de segurança. O primeiro passo consiste em manter o sistema operacional, os navegadores e todos os programas constantemente atualizados, garantindo que falhas de segurança conhecidas sejam corrigidas antes que invasores possam explorá-las. Em paralelo, a utilização de soluções antivírus e antimalware confiáveis, com proteção em tempo real e monitoramento comportamental ativados, ajuda a detectar e bloquear tanto o sequestro de arquivos característico dos ransomwares quanto a captura silenciosa de digitação realizada pelos keyloggers. A conscientização do usuário também desempenha um papel decisivo, exigindo cautela redobrada ao abrir anexos de e-mails desconhecidos, clicar em links suspeitos ou baixar softwares de fontes não oficiais, que são os principais vetores de infecção. Para mitigar especificamente o impacto dos ransomwares, a realização regular de backups seguindo a regra 3-2-1 — mantendo cópias em locais distintos e ao menos uma desconectada da rede — assegura a recuperação das informações sem a necessidade de ceder a extorsões. Já contra os keyloggers, recomenda-se o uso de gerenciadores de senhas com preenchimento automático, autenticação de dois fatores (2FA) e teclados virtuais para operações sensíveis, reduzindo a exposição das credenciais digitadas no teclado físico. Por fim, aplicar o princípio do menor privilégio nas contas de usuário impede que códigos maliciosos obtenham permissões administrativas para comprometer todo o sistema.

Fim do Projeto
