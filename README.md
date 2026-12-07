# desafio2-DIO

# Laboratório de Cibersegurança — Simulação de Ransomware

## Registro de atividade — Etapa 01
**Preparação do ambiente de desenvolvimento**

Foi criada a pasta `C:\Laboratorio-Malwares` para armazenar os arquivos do laboratório. Em seguida, foi criado um ambiente virtual Python utilizando o comando `python -m venv .venv`, com posterior ativação pelo terminal.

O objetivo dessa etapa foi organizar o ambiente de desenvolvimento e manter as dependências do projeto isoladas.

**Registro de evidência**

- **Evidência 01 — Preparação do ambiente**
- Imagem: `lab-malweares.png`
- Descrição: criação da pasta do projeto, configuração do ambiente virtual e ativação do ambiente `.venv`.
- Resultado: ambiente virtual criado e ativado com sucesso.

---

## Registro de atividade — Etapa 02
**Geração da chave de criptografia**

Foi desenvolvido o script `gerar_chave.py`, utilizando a biblioteca `cryptography`, especificamente o módulo Fernet.

O script utiliza o método `Fernet.generate_key()` para gerar uma chave de teste e armazená-la no arquivo `chave_teste.key`.

Essa chave será utilizada posteriormente nos processos de criptografia e descriptografia dos arquivos de teste.

**Registro de evidência**

- **Evidência 02 — Geração da chave**
- Imagem: `gerar chave.png`
- Descrição: código-fonte do script e execução no terminal.
- Resultado: mensagem de confirmação `Chave de teste gerada com sucesso!`.

---

## Registro de atividade — Etapa 03
**Criação do arquivo de teste**

Foi criado um arquivo fictício chamado `documento_teste.txt`, armazenado na pasta `arquivos_teste`.

O arquivo contém um texto simples, utilizado exclusivamente para demonstrar o funcionamento dos processos de criptografia e recuperação.

**Registro de evidência**

- **Evidência 03 — Arquivo original**
- Descrição: arquivo fictício utilizado como objeto do experimento.
- Resultado: arquivo de teste criado e preservado.

---

## Registro de atividade — Etapa 04
**Criptografia do arquivo de teste**

Foi desenvolvido e executado o script `criptografar_teste.py`, responsável por ler o arquivo de teste e gerar uma cópia criptografada com a extensão `.fernet`.

O processo utilizou a chave gerada anteriormente. O arquivo original foi preservado, evitando alterações ou perda do conteúdo inicial.

**Registro de evidência**

- **Evidência 04 — Criptografia**
- Descrição: execução do script de criptografia e criação do arquivo `documento_teste.txt.fernet`.
- Resultado: cópia criptografada criada com sucesso e arquivo original preservado.

---

## Registro de atividade — Etapa 05
**Descriptografia do arquivo**

Foi desenvolvido e executado o script `descriptografar_teste.py`, responsável por utilizar a chave de teste para recuperar o conteúdo do arquivo criptografado.

O resultado foi salvo em um novo arquivo chamado `documento_recuperado.txt`, sem sobrescrever o arquivo original.

**Registro de evidência**

- **Evidência 05 — Descriptografia**
- Descrição: execução do script de recuperação do arquivo.
- Resultado: mensagem `Descriptografia concluída com sucesso!`.

---

## Registro de atividade — Etapa 06
**Organização dos arquivos do laboratório**

Os arquivos utilizados durante a demonstração foram organizados nas pastas do projeto:

- `scripts`: contém os scripts Python desenvolvidos.
- `arquivos_teste`: contém o arquivo original, a cópia criptografada e o arquivo recuperado.
- `evidencias`: destinada ao armazenamento das capturas de tela do laboratório.

A chave de teste foi mantida na pasta principal do projeto.

---

## Registro de atividade — Etapa 07
**Validação da integridade dos arquivos**

Após a descriptografia, foi executado o comando `fc /b` no Prompt de Comando do Windows para realizar uma comparação binária entre o arquivo original e o arquivo recuperado.

Comando utilizado:

`fc /b arquivos_teste\documento_teste.txt arquivos_teste\documento_recuperado.txt`

O terminal apresentou a mensagem:

`FC: nenhuma diferença encontrada`

Esse resultado confirmou que o arquivo recuperado possui o mesmo conteúdo binário do arquivo original.

**Registro de evidência**

- **Evidência 07 — Comparação binária dos arquivos**
- Imagem: `fc.png`
- Descrição: execução do comando de comparação binária.
- Resultado: nenhuma diferença encontrada entre os arquivos.

---

## Considerações finais

O laboratório demonstrou, em ambiente controlado, um processo básico de geração de chave, criptografia e recuperação de um arquivo fictício utilizando Python e a biblioteca Fernet.

A comparação binária confirmou que o arquivo recuperado permaneceu idêntico ao original.

A atividade teve finalidade exclusivamente educacional, com utilização de arquivos de teste e preservação do documento original.

**Observação de segurança:** a chave de criptografia deve ser mantida em local seguro e não deve ser publicada junto ao código-fonte em repositórios públicos.
