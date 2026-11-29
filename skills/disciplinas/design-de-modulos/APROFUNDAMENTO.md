# Aprofundamento

Como aprofundar com segurança um agrupamento de módulos rasos, dadas as suas dependências. Pressupõe o vocabulário de [SKILL.md](SKILL.md): **módulo**, **interface**, **seam**, **adaptador**.

## Categorias de dependência

Ao avaliar um candidato a aprofundamento, classifique suas dependências. A categoria determina como o módulo aprofundado é testado através do seu seam.

### 1. Em processo

Computação pura, estado em memória, sem I/O. Sempre aprofundável: funda os módulos e teste direto pela nova interface. Nenhum adaptador necessário.

### 2. Substituível localmente

Dependências que têm substitutos locais de teste (PGLite para Postgres, sistema de arquivos em memória). Aprofundável se o substituto existir. O módulo aprofundado é testado com o substituto rodando na suíte de testes. O seam é interno; sem porta na interface externa do módulo.

### 3. Remota mas sua (Ports & Adapters)

Seus próprios serviços do outro lado de uma fronteira de rede (microsserviços, APIs internas). Defina uma **porta** (interface) no seam. O módulo profundo é dono da lógica; o transporte é injetado como **adaptador**. Os testes usam um adaptador em memória. A produção usa um adaptador HTTP/gRPC/fila.

Formato da recomendação: *"Defina uma porta no seam, implemente um adaptador HTTP para produção e um adaptador em memória para testes, de modo que a lógica fique em um módulo profundo mesmo implantada através de uma rede."*

### 4. Externa de verdade (Mock)

Serviços de terceiros (Stripe, Twilio etc.) que você não controla. O módulo aprofundado recebe a dependência externa como porta injetada; os testes fornecem um adaptador mock.

## Disciplina de seams

- **Um adaptador significa um seam hipotético. Dois adaptadores significam um real.** Não introduza uma porta a menos que ao menos dois adaptadores se justifiquem (tipicamente produção + teste). Um seam de adaptador único é só indireção.
- **Seams internos versus externos.** Um módulo profundo pode ter seams internos (privados à implementação, usados pelos próprios testes) além do seam externo em sua interface. Não exponha seams internos pela interface só porque os testes os usam.

## Estratégia de teste: substitua, não empilhe

- Testes unitários antigos sobre módulos rasos viram desperdício quando existem testes na interface do módulo aprofundado; apague-os.
- Escreva testes novos na interface do módulo aprofundado. A **interface é a superfície de teste**.
- Os testes asserem resultados observáveis pela interface, não estado interno.
- Os testes devem sobreviver a refatorações internas, pois descrevem comportamento, não implementação. Se um teste precisa mudar quando a implementação muda, ele está testando além da interface.
