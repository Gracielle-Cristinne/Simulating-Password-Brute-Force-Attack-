# DVWA 

## Preparação das Wordlists

**Objetivo:** Criar listas simples de usuários e senhas para utilização no ambiente de testes.

Foram criados dois arquivos:

- `users2.txt`: contém os possíveis nomes de usuários.
- `pass2.txt`: contém senhas de teste.

**Comandos utilizados:**

```bash
echo -e 'user\nmsfadmin\nadmin\nroot' > users2.txt

echo -e '123456\npassword\nqwerty\nmsfadmin' > pass2.txt
```

**Explicação:**
- `users2.txt`: armazena os nomes de usuários.
- `pass2.txt`: armazena as senhas utilizadas no laboratório.

## Utilização do Medusa
Foi utilizada a ferramenta Medusa, por meio do módulo HTTP, para estudar os parâmetros de autenticação e as respostas retornadas pela aplicação DVWA.
```bash
medusa -h ip_metasploitable -U users.txt -P pass.txt -M http \
-m PAGE: 'link da página (/dvwa/login.php') \
-m FORM: 'username=^USER^&password=^PASS^&login=login'
-m 'FAIL=Login failed' -t 6
```

**Parâmetros estudados:**
- `-h`: identifica o endereço do servidor de destino.
- `-U`: indica o arquivo de usuários.
- `-P`: indica o arquivo de senhas.
- `-M http`: seleciona o módulo HTTP.
- `-m PAGE`: representa o caminho da página de autenticação.
- `-m FORM`: representa os parâmetros enviados pelo formulário.
- `-m FAIL`: identifica uma mensagem associada à falha de autenticação.
- `-t`: configura a quantidade de tarefas simultâneas.

**Observação:** O funcionamento depende da estrutura do formulário, dos parâmetros HTTP e das respostas configuradas na aplicação.

## Análise das respostas HTTP
Durante a atividade, foi estudado como o Medusa interpreta as respostas recebidas pelo formulário de autenticação.
A mensagem `Login failed` foi utilizada como referência para compreender a identificação de tentativas de autenticação malsucedidas.

## Validação do acesso
Após a simulação, foi realizada a verificação manual das credenciais de teste no formulário de autenticação do DVWA.
