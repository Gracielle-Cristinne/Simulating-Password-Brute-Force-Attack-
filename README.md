# Simulando um Ataque de Brute Force de Senhas com Medusa e Kali Linux

Projeto prático de cibersegurança utilizando Kali Linux, Medusa e ambientes vulneráveis para simulação de ataques de força bruta em serviços FTP, SMB e aplicações web (DVWA). Inclui reconhecimento de rede, enumeração de serviços e usuários, análise de autenticação, validação de acessos e estratégias de mitigação.

## Ferramentas utilizadas
| Ferramenta | Finalidade |
|---|---|
| Oracle VirtualBox | Virtualização das máquinas |
| Kali Linux | Sistema operacional utilizado nos testes |
| Metasploitable 2 | Ambiente virtual vulnerável |
| Medusa | Simulação de tentativas de autenticação |
| Nmap | Reconhecimento e identificação de serviços |
| Enum4linux | Enumeração de informações relacionadas ao SMB |
| SMBClient | Interação com serviços SMB |
| DVWA | Aplicação web vulnerável para fins educacionais |
| Firefox | Análise de requisições HTTP |

# 1. Configuração do laboratório

## 1.1. Download das ferramentas
Realizar o download dos seguintes recursos:

- **Oracle VirtualBox:** https://www.virtualbox.org/wiki/Downloads
- **Kali Linux:** https://www.kali.org/get-kali/#kali-virtual-machines
- **Metasploitable 2:** https://sourceforge.net/projects/metasploitable2/

Para o Kali Linux, selecionar a versão disponibilizada para VirtualBox.
Para o Metasploitable 2, pesquisar no Google "Metasploitable 2 sourceforge".

## 1.2. Criação das máquinas virtuais
Após realizar os downloads, criar as duas máquinas virtuais no Oracle VirtualBox.

**Kali Linux:**
1. Selecionar a opção "Novo".
2. Definir um nome para a máquina virtual.
3. Selecionar a opção para utilizar um disco rígido virtual existente.
4. Localizar e selecionar o Kali Linux.
5. Finalizar a criação.

**Metasploitable 2:**
1. Selecionar a opção "Novo".
2. Definir um nome para a máquina virtual.
3. Selecionar a opção para utilizar um disco rígido virtual existente.
4. Localizar e selecionar o Metasploitable 2.
5. Finalizar a criação.

**Observação:** As configurações de memória, processador e demais recursos devem ser ajustadas conforme a capacidade do computador utilizado.

## 1.3. Configuração da rede
Para permitir a comunicação entre as máquinas virtuais, configurar ambas utilizando o modo Host-only.

Procedimento:
1. Selecionar a máquina virtual.
2. Abrir as configurações.
3. Acessar a opção "Rede".
4. Localizar o campo "Conectado a:".
5. Selecionar "Placa de Rede Exclusiva de Hospedeiro (Host-only Adapter)".
6. Salvar as alterações.

O procedimento deve ser repetido nas duas máquinas virtuais.

# 2. Reconhecimento e enumeração de serviços
Antes de realizar os testes, é necessário identificar a máquina vulnerável e verificar quais serviços estão disponíveis.

### 2.1. Identificação da máquina
Após iniciar as máquinas virtuais, identificar o endereço IP do Metasploitable 2.

# 3. Cenários de teste

## 3.1. FTP – Simulação de força bruta
Objetivo: Simular um cenário envolvendo um servidor FTP com possíveis falhas de segurança, verificando a exposição do serviço e os riscos associados à utilização de credenciais fracas.

Atividades realizadas:
- Identificação e reconhecimento do serviço FTP utilizando Nmap.
- Verificação da disponibilidade do serviço.
- Utilização do Medusa para simulação de tentativas automatizadas de autenticação.
- Utilização de listas de possíveis usuários e senhas.
- Validação manual da autenticação no serviço FTP.

Resultados obtidos: Foi possível identificar o serviço FTP ativo e validar o acesso utilizando credenciais identificadas durante os testes.

## 3.2. DVWA – Ataques de força bruta em formulários web
Objetivo: Simular tentativas automatizadas de autenticação em uma aplicação web vulnerável, compreendendo como formulários de login podem ser explorados quando não possuem mecanismos adequados de proteção.

Atividades realizadas:
- Utilização do DVWA como ambiente controlado de testes.
- Análise das requisições HTTP por meio das ferramentas de desenvolvedor do Firefox.
- Identificação dos parâmetros utilizados no formulário de autenticação.
- Utilização do Medusa para simulação de tentativas automatizadas de login.
- Análise das respostas da aplicação durante os testes.

Resultados obtidos: Foi possível compreender como ferramentas automatizadas interagem com formulários de autenticação web, como as requisições HTTP podem ser analisadas e como mecanismos de proteção podem dificultar tentativas indevidas de acesso.

## 3.3 SMB – Enumeração de usuários e Password Spraying
Objetivo: Simular um cenário de exposição de informações em um serviço SMB, explorando conceitos de enumeração de usuários e Password Spraying para compreender os riscos associados a senhas fracas.

Atividades realizadas:
- Identificação do serviço SMB no ambiente vulnerável.
- Enumeração de usuários e informações disponíveis utilizando Enum4linux.
- Criação de listas de usuários e senhas para os testes.
- Simulação de Password Spraying utilizando Medusa.
- Validação de autenticação e identificação de compartilhamentos utilizando SMBClient.

Resultados obtidos: Foi possível compreender o processo de enumeração de usuários, estudar a técnica de Password Spraying e validar o acesso aos compartilhamentos disponibilizados pelo serviço SMB.

# 4. Medidas de mitigação
- Política de senhas fortes: exigir senhas complexas e evitar combinações comuns ou facilmente descobertas.
- Autenticação multifator (MFA): adicionar uma camada extra de segurança aos processos de autenticação.
- Limitação de tentativas de login: implementar mecanismos de controle e bloqueio temporário após sucessivas tentativas inválidas.
- Proteção de formulários web: utilizar mecanismos de proteção contra automação abusiva e tokens CSRF quando aplicável.
- Segurança dos serviços SMB: restringir o acesso aos compartilhamentos, aplicar permissões adequadas e desabilitar versões inseguras do protocolo.
- Atualização dos sistemas: manter sistemas operacionais, aplicações e serviços atualizados.
- Desativação de serviços desnecessários: reduzir a superfície de ataque, mantendo ativos somente os serviços realmente utilizados.
- Monitoramento e auditoria: acompanhar tentativas de autenticação e identificar comportamentos suspeitos.

# 5. Conclusão
A realização dos desafios proporcionou uma experiência prática sobre técnicas de reconhecimento, enumeração e identificação de vulnerabilidades em ambientes computacionais.

Durante as atividades, foram utilizadas ferramentas como Nmap, Medusa, Enum4linux e SMBClient, além da análise de requisições HTTP por meio do navegador Firefox.

Os exercícios permitiram compreender como serviços expostos, configurações inadequadas e senhas fracas podem representar riscos à segurança de sistemas e redes.

Conclui-se que a segurança da informação depende não apenas da identificação de vulnerabilidades, mas também da aplicação de medidas preventivas e corretivas para reduzir a possibilidade de exploração e fortalecer a proteção dos ambientes computacionais.

⚠️ Aviso de segurança
Este projeto possui finalidade exclusivamente educacional. Todas as atividades devem ser realizadas em ambientes virtuais controlados e autorizados, sem direcionar testes a sistemas ou redes de terceiros.
👨‍💻 Autor
Projeto desenvolvido como parte dos desafios práticos de aprendizado em cibersegurança da DIO (Digital Innovation One) juntamente com o Santander.
