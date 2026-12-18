# lab-seguranca-ransomware-keylogger
Laboratório educacional em Python analisando o funcionamento de Ransomware e Keylogger em ambiente controlado, com foco em sinais de comprometimento (IoCs) e estratégias de Defesa em Profundidade.

![Captura de dados do laboratório](capturadados.png)

# Estudo de Ameaças Digitais: Análise de Ransomware, Keylogger e Estratégias de Defesa

> **Aviso Legal:** Este repositório tem finalidade exclusivamente educacional. Ele documenta meus estudos e testes práticos realizados em um ambiente 100% controlado e isolado (laboratório local/máquina virtual). Os arquivos e reflexões aqui presentes servem apenas para compreender o funcionamento dessas ameaças e aprimorar técnicas de defesa.

---

## Sobre o Projeto e Objetivos

Durante o curso, mergulhei na prática para entender como dois dos tipos de malware mais comuns — **Ransomware** e **Keylogger** — operam por baixo dos panos. Mais do que apenas escrever ou ler códigos, o grande objetivo aqui foi conectar a teoria à prática para responder à pergunta mais importante da segurança da informação: *como nos protegemos disso no mundo real?*

Ao longo desta documentação, você vai encontrar:
- A arquitetura e o ciclo de vida de ataques de **Ransomware** e **Keylogger**.
- Uma análise comentada dos tópicos do curso e dos scripts desenvolvidos no laboratório.
- Os principais vetores de infecção e falhas humanas exploradas.
- Estratégias práticas de **detecção, mitigação e Defesa em Profundidade**.

---

## 1. Análise Conceitual: Ransomware

O ransomware é um malware projetado para bloquear o acesso a dados ou sistemas — normalmente usando criptografia — e exigir um pagamento (resgate) em troca da chave que libera os arquivos novamente.

### Como ele funciona na prática (visão geral)
1. **Vetor de Entrada:** Quase sempre começa com phishing (anexos ou links maliciosos), exploração de serviços expostos (como RDP) ou credenciais vazadas.
2. **Descoberta e Movimentação:** Uma vez lá dentro, ele mapeia arquivos de alto valor (documentos, bancos de dados, backups acessíveis na rede) e tenta escalar privilégios.
3. **Criptografia:** Costuma combinar algoritmos simétricos (por serem rápidos em grandes volumes de dados) com assimétricos (para proteger a chave).
4. **Extorsão:** Exibe uma nota de resgate explicando como entrar em contato e efetuar o pagamento.

### O que fizemos no Laboratório (Tópicos do Curso)
* **Construindo nosso Ambiente:** Para não correr nenhum risco, toda a simulação foi isolada em uma pasta dedicada (`test_files`), garantindo que nenhum arquivo real do sistema fosse afetado.
* **Criando e Analisando as Funções do Ransomware:** No arquivo `ransoware.py`, o processo foi dividido em etapas bem claras: geração e leitura de uma chave simétrica com a biblioteca `Fernet`, varredura recursiva do diretório com `os.walk`, criptografia dos bytes de cada arquivo e criação da nota de resgate `LEIA ISSO.txt`. Um ponto interessante de análise é que a varredura faz uma exclusão simples por nome (ignorando o próprio script e arquivos `.key`), sem filtrar arquivos como o script de descriptografia ou a própria nota de resgate[cite: 4, 5, 6].
* **Executando o Script e Criptografando os Arquivos:** Ao rodar o script em lote, o conteúdo dos arquivos dentro de `test_files` foi alterado e o aviso de resgate foi gerado na pasta de trabalho[cite: 5, 6].
* **Descriptografando os Arquivos:** Para reverter o processo, o script `descriptografar.py` lê a `chave.key` salva no ambiente e aplica o método `Fernet.decrypt`, restaurando os dados originais da pasta alvo[cite: 4].

---

## 2. Análise Conceitual: Keylogger

O keylogger é uma ferramenta de monitoramento que registra silenciosamente tudo o que o usuário digita, com o foco claro de capturar informações sensíveis como senhas, dados bancários e mensagens privadas.

### Como ele funciona na prática (visão geral)
1. **Instalação:** Geralmente chega através de engenharia social, softwares piratas ou como carga secundária trazida por outro malware.
2. **Interceptação:** Atua em nível de sistema operacional (usando hooks de teclado ou APIs de entrada) ou, em casos mais avançados, em nível de driver ou hardware.
3. **Armazenamento e Exfiltração:** Salva o que foi digitado localmente (ou na memória) e envia esses registros de tempos em tempos para um servidor externo (via e-mail, HTTP ou DNS).
4. **Furtividade:** Tenta se camuflar entre processos legítimos e configurar persistência para rodar sempre que o sistema é ligado.

### O que fizemos no Laboratório (Tópicos do Curso)
* **Criando e Rodando nosso Keylogger:** No arquivo `keylogger.pyw`, usamos um listener da biblioteca `pynput` para capturar os pressionamentos de tecla e gravá-los no arquivo `log.txt` (em UTF-8). O código trata teclas especiais (como espaço e enter) e ignora modificadores definidos no conjunto `IGNORAR` (como Shift, Ctrl e Alt) para manter o log legível[cite: 1].
* **Tornando o Keylogger invisível para o usuário:** O uso da extensão `.pyw` (no Windows) faz com que o script seja executado sem abrir uma janela de console visível, ilustrando como ameaças reais tentam reduzir qualquer sinal visual para a vítima[cite: 1].
* **Enviando e Exportando Dados em Ambiente Controlado:** No arquivo `keylogger_email.py`, as teclas capturadas ficam acumuladas em memória na variável `log` e um `Timer` dispara o envio automático a cada 60 segundos via SMTP (`smtp.gmail.com:587` com `STARTTLS`), limpando o buffer logo em seguida[cite: 2].
  > **Nota importante de segurança:** Em projetos reais e repositórios públicos, nunca se deve deixar credenciais ou senhas de aplicativo em texto claro no código (como ocorre no exemplo didático de laboratório). Em um cenário prático, essas credenciais e tokens de teste devem ser imediatamente revogados antes da publicação[cite: 2, 3].

---

## 3. Como podemos nos proteger? (Defesa em Profundidade)

Ver esses scripts funcionando de forma tão simples deixa uma lição clara: não existe uma única ferramenta milagrosa. A proteção real vem de camadas independentes trabalhando juntas — o conceito de **Defesa em Profundidade**.

| Camada de Defesa | Como atua contra Ransomware e Keyloggers |
| :--- | :--- |
| **Antivírus / EDR** | Detecta assinaturas conhecidas, bloqueia comportamentos anômalos (ex.: alteração em massa de arquivos) e monitora hooks de teclado suspeitos. |
| **Firewall e Monitoramento de Rede** | Bloqueia conexões de saída não autorizadas, impedindo comunicação com servidores de comando e controle (C2) e exfiltração de dados via SMTP/HTTP. |
| **Sandboxing e Ambientes Isolados** | Permite executar e analisar arquivos suspeitos em um ambiente descartável sem comprometer o sistema principal. |
| **Backup (Regra 3-2-1)** | Manter 3 cópias dos dados, em 2 mídias diferentes, com 1 cópia *offline*/imutável neutraliza totalmente o poder de extorsão do ransomware. |
| **Menor Privilégio e MFA** | Limitar permissões de administrador reduz o raio de estrago de um malware; já a autenticação multifator (MFA) protege a conta mesmo que uma senha seja capturada por um keylogger. |
| **Conscientização do Usuário** | Treinamento contínuo para reconhecer phishing, anexos suspeitos e evitar práticas inseguras de navegação e download. |
| **Patches e Atualizações** | Corrige falhas conhecidas no sistema operacional e nos aplicativos antes que possam ser exploradas. |

---

## 4. Como Detectar Sinais de Comprometimento (IoCs)

Ficar atento ao comportamento do sistema ajuda a identificar uma infecção logo no início:
- **Uso anômalo de CPU/Disco:** Criptografia em lote costuma elevar drasticamente o uso de leitura e escrita (I/O) no disco.
- **Alteração em massa de extensões** e surgimento de arquivos de texto desconhecidos (como notas de resgate) nas pastas de usuário.
- **Tráfego de saída incomum:** Conexões periódicas para servidores SMTP, domínios ou IPs desconhecidos (típico de exfiltração de logs).
- **Entradas inesperadas de persistência:** Novos scripts ou programas desconhecidos configurados para iniciar automaticamente com o sistema.

---

## Conclusão e Aprendizados

Colocar a mão na massa nesse laboratório mostrou o quanto técnicas relativamente simples em Python conseguem reproduzir a lógica central de ataques reais. Ao mesmo tempo, reforçou que a segurança da informação depende do equilíbrio entre **controles técnicos bem configurados**, **monitoramento contínuo** e, acima de tudo, **conscientização do fator humano**.
