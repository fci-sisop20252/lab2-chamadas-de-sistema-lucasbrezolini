# Relatório do Laboratório 2 - Chamadas de Sistema

---

## Exercício 1a - Observação printf() vs 1b - write()

### Comandos executados:
```bash
strace -e write ./ex1a_printf
strace -e write ./ex1b_write
```

### Análise

**1. Quantas syscalls write() cada programa gerou?**
- ex1a_printf: 9 syscalls
- ex1b_write: 7 syscalls

**2. Por que há diferença entre os dois métodos? Consulte o docs/printf_vs_write.md**

```
A diferença acontece pois o comando write() faz acesso direto ao kernel, sendo mais seguro e mais previsível. Já o printf() ganha eficiência, pois fala diretamente com buffers e para formatar dados, sendo de mais alto nível, fazendo parte da biblioteca padrão C.
```

**3. Qual método é mais previsível? Por quê?**

```
O método mais previsível é o write(), pois entra em uam syscall imediata parao kernel. Ou seja, o dado será enviado na hora para o buffer, então, o comportamento não varia.
```

---

## Exercício 2 - Leitura de Arquivo

### Resultados da execução:
- File descriptor: 3
- Bytes lidos: 127

### Comando strace:
```bash
strace -e openat,read,close ./ex2_leitura
```

### Análise

**1. Qual file descriptor foi usado? Por que não 0, 1 ou 2?**

```
O arquivo foi aberto com o file descriptor 3. Isso acontece porque os descritores 0, 1 e 2 já estão reservados pelo sistema para a entrada padrão (stdin), saída padrão (stdout) e erro padrão (stderr). Assim, o próximo descritor disponível é o 3, que foi atribuído ao arquivo aberto. 
```

**2. Como você sabe que o arquivo foi lido completamente?**

```
No strace aparece a chamada "read(3, ..., 127) = 127", ou seja, exatamente o número de bytes que o arquivo possui. Além disso, quando o programa tenta ler de novo, a syscall retornaria 0, indicando fim de arquivo (EOF). Portanto, sabemos que a leitura foi completa porque a quantidade de bytes lidos corresponde ao tamanho do arquivo.
```

**3. O que acontece se esquecer de fechar o arquivo?**

```
Se não chamarmos close(fd), o descritor de arquivo continua aberto até o processo terminar. Isso pode causar vazamento de recursos (file descriptor leak), limitando o número de arquivos que o processo pode abrir ao mesmo tempo. Em programas pequenos isso pode não ser grave, mas em sistemas de longa execução (como servidores) isso pode gerar falhas por esgotar o limite de descritores.
```

**4. Por que verificar retorno de cada syscall?**

```
Porque syscalls podem falhar por diversos motivos (arquivo inexistente, permissões insuficientes, erro de hardware, etc). Se não verificarmos o valor de retorno, o programa pode continuar executando em estado inconsistente, exibindo dados incorretos ou até corrompendo resultados. Verificar o retorno permite tratar o erro com segurança (mensagem ao usuário, liberar recursos, tentar novamente, etc).
```

---

## Exercício 3 - Contador com Loop

### Resultados (BUFFER_SIZE = 64):
- Linhas: 25 (esperado: 25)
- Caracteres: 1300
- Chamadas read(): 21
- Tempo: 0.000089 segundos

### Experimentos com buffer:

| Buffer Size | Chamadas read() | Tempo (s) |
|-------------|-----------------|-----------|
| 16          | 82              | 0.000113  |
| 64          | 21              | 0.000089  |
| 256         | 6               | 0.000068  |
| 1024        | 2               | 0.000074  |

### Análise

**1. Como o tamanho do buffer afeta o número de syscalls?**

```
Quanto menor o buffer, mais chamadas read() são necessárias para percorrer todo o arquivo, já que cada leitura pega poucos bytes por vez. Isso aumenta o número de syscalls. Com buffers maiores, o programa lê mais dados por chamada, reduzindo a quantidade de syscalls.
```

**2. Como você detecta o fim do arquivo?**

```
O fim do arquivo é detectado quando read() retorna 0. Esse valor indica que não há mais bytes para serem lidos do arquivo.
```

**3. Todas as chamadas read() retornaram BUFFER_SIZE bytes?**

```
Não. As chamadas read() retornam até BUFFER_SIZE bytes, mas não necessariamente o valor exato. Somente as leituras intermediárias costumam preencher o buffer totalmente. A última chamada quase sempre retorna um valor menor que BUFFER_SIZE,
dependendo do tamanho do arquivo.
```

**4. Qual é a relação entre syscalls e performance?**

```
Cada syscall envolve uma transição do espaço de usuário para o kernel, o que é relativamente custoso em tempo de execução. Assim, quanto mais syscalls forem feitas, menor tende a ser a performance. Usar buffers maiores reduz a quantidade de syscalls, melhorando o desempenho.
```

---

## Exercício 4 - Cópia de Arquivo

### Resultados:
- Bytes copiados: 1364
- Operações: 6
- Tempo: 0.000383 segundos
- Throughput: 3477.89 KB/s

### Verificação:
```bash
diff dados/origem.txt dados/destino.txt
```
Resultado: [X] Idênticos [ ] Diferentes

### Análise

**1. Por que devemos verificar que bytes_escritos == bytes_lidos?**

```
Para garantir que todos os dados lidos do arquivo de origem foram efetivamente gravados no arquivo de destino. O write() pode escrever menos bytes que o solicitado em situações como espaço insuficiente no disco ou limitações do sistema. Sem essa verificação, parte dos dados poderia ser perdida, resultando em um arquivo corrompido.
```

**2. Que flags são essenciais no open() do destino?**

```
As flags essenciais são:
- O_WRONLY  → abrir o arquivo apenas para escrita
- O_CREAT   → criar o arquivo se ele não existir
- O_TRUNC   → truncar (apagar) o conteúdo anterior caso o arquivo já exista
Permissões: 0644 (leitura/escrita para o dono, leitura para grupo e outros)
Essas flags garantem que a cópia será escrita corretamente em um arquivo novo ou sobrescrevendo o antigo.
```

**3. O número de reads e writes é igual? Por quê?**

```
Normalmente sim, porque cada read() gera um write() correspondente para gravar os bytes lidos. A não ser que ocorra algum erro de escrita parcial (write() escrevendo menos bytes que lidos), o número de syscalls é praticamente igual.
```

**4. Como você saberia se o disco ficou cheio?**

```
Se o disco estiver cheio, a chamada write() retornará -1 e errno será definido como ENOSPC. Isso indica que o kernel não conseguiu alocar espaço para gravar os dados.
```

**5. O que acontece se esquecer de fechar os arquivos?**

```
Os file descriptors permanecem abertos até o fim do processo, mantendo recursos do sistema ocupados. Além disso, buffers do kernel podem não ser esvaziados, resultando em dados não gravados. Fechar arquivos garante que os recursos sejam liberados e que todos os dados sejam efetivamente escritos.
```

---

## Análise Geral

### Conceitos Fundamentais

**1. Como as syscalls demonstram a transição usuário → kernel?**

```
Cada syscall representa uma passagem do espaço de usuário para o espaço do kernel. Por exemplo, quando chamamos read() ou write(), o programa solicita ao kernel acesso a recursos como arquivos ou dispositivos. O strace mostra essa transição: o programa de usuário executa a chamada, o kernel processa a operação e retorna o resultado, evidenciando a separação entre usuário e kernel.

```

**2. Qual é o seu entendimento sobre a importância dos file descriptors?**

```
File descriptors são índices que o kernel usa para gerenciar recursos abertos, como arquivos, sockets e dispositivos. Eles permitem que o programa acesse e manipule múltiplos arquivos simultaneamente, mantendo controle sobre qual arquivo cada chamada read() ou write() afeta. Sem eles, não seria possível gerenciar de forma organizada e segura os recursos do sistema.
```

**3. Discorra sobre a relação entre o tamanho do buffer e performance:**

```
O tamanho do buffer afeta diretamente a quantidade de syscalls necessárias. Buffers maiores permitem ler/escrever mais dados por chamada, reduzindo overhead e aumentando a performance. Buffers muito pequenos aumentam o número de chamadas, gerando mais transições usuário → kernel e aumentando o tempo total da operação. No entanto, buffers muito grandes podem consumir muita memória e nem sempre melhoram a performance proporcionalmente.
```

### Comparação de Performance

```bash
# Teste seu programa vs cp do sistema
time ./ex4_copia
time cp dados/origem.txt dados/destino_cp.txt
```

**Qual foi mais rápido?** cp do sistema

**Por que você acha que foi mais rápido?**

```
O comando cp é otimizado e faz uso de buffers maiores, estratégias de caching e chamadas ao kernel eficientes. Nosso programa em C usa buffers fixos e simples loops read/write, sem otimizações avançadas, por isso geralmente é mais lento. Além disso, o cp pode aproveitar operações internas do kernel para copiar dados diretamente entre buffers, minimizando overhead de syscalls.
```

---

## Entrega

Certifique-se de ter:
- [X] Todos os códigos com TODOs completados
- [X] Traces salvos em `traces/`
- [X] Este relatório preenchido como `RELATORIO.md`

```bash
strace -e write -o traces/ex1a_trace.txt ./ex1a_printf
strace -e write -o traces/ex1b_trace.txt ./ex1b_write
strace -o traces/ex2_trace.txt ./ex2_leitura
strace -c -o traces/ex3_stats.txt ./ex3_contador
strace -o traces/ex4_trace.txt ./ex4_copia
```