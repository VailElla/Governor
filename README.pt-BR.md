<p align="center">
  <a href="./README.md">English</a> &nbsp;·&nbsp; <a href="./README.zh-CN.md">简体中文</a> &nbsp;·&nbsp; <a href="./README.zh-TW.md">繁體中文</a> &nbsp;·&nbsp; <a href="./README.ja.md">日本語</a> &nbsp;·&nbsp; <a href="./README.ko.md">한국어</a><br>
  <a href="./README.es.md">Español</a> &nbsp;·&nbsp; <a href="./README.fr.md">Français</a> &nbsp;·&nbsp; <a href="./README.de.md">Deutsch</a> &nbsp;·&nbsp; <a href="./README.ru.md">Русский</a> &nbsp;·&nbsp; <strong>Português</strong>
</p>

<p align="center">
<img src="Resources/GovernorIcon-RBY-Ring.png" width="128" height="128" alt="Governor icon">
</p>

<h1 align="center">Governor</h1>

<p align="center">
Ferramenta da barra de menus que alterna automaticamente os modos de energia do macOS com base no tempo de inatividade do usuário e na utilização média da CPU nos últimos 15 segundos.
</p>

<p align="center"><strong>v0.2.3 · settings hover help fix · build 7</strong></p>

> [!IMPORTANT]
> Os pacotes v0.2.3 construídos por `script/package_test_release.sh` estão marcados como `UNNOTARIZED`. Verifique a fonte e o SHA-256 de cada download antes de instalá-los manualmente. Essas construções usam assinaturas ad hoc e carecem tanto da assinatura do Developer ID quanto da notarização da Apple. O Gatekeeper bloqueia o primeiro lançamento. A Apple exige notarização para aplicativos com um LaunchDaemon `SMAppService`, portanto essas construções não podem registrar um Helper raiz persistente. A construção 7 solicita autorização de administrador na primeira vez que você ativa a troca automática em cada processo Governor. A autorização expira ao sair, e nenhuma entrada aparece em Login Items.

## Recursos

- Seleciona automaticamente os modos disponíveis entre Baixa Potência, Automático e Alta Potência.
- Usa a média de uso da CPU nos últimos 15 segundos como base de carga, sem usar valores instantâneos.
- Entra em Baixa Potência quando o usuário esteve inativo por muito tempo e a carga é baixa; reavalia imediatamente após retomar as operações.
- Retorna automaticamente ao Automático quando a Alta Potência não estiver disponível, sem adivinhar capacidades com base no nome do modelo.
- Você pode optar por salvar o brilho da tela integrado antes de entrar em Baixa Potência, e ele retomará após sair após um período de espera definido.
- Os estados ativo e inativo usam intervalos de detecção separados, com segundos como unidade padrão; para estados ativo, você pode selecionar milissegundos, segundos ou minutos, enquanto para estados inativo, você pode selecionar milissegundos ou segundos.
- Na janela de configurações, você pode escolher `English` ou `中文`. English é o padrão no primeiro início de execução; se a linguagem preferida do sistema for detectada como chinês, chinês é o padrão no primeiro início de execução. Essa configuração é salva após seleção manual e não será substituída por alterações posteriores da linguagem do sistema.
- Na janela de configurações, você pode restaurar instantaneamente os valores padrão das regras e opções sem alterar o estado atual do interruptor de automação.
- Quando o sistema detecta que o usuário altera manualmente o modo nas configurações do sistema ou em outro software, você pode selecionar nas configurações se deseja pausar o controle automático.
- Quando a automação está desativada ou você sai normalmente, o modo anterior à tomada de controle é restaurado assim que as condições de segurança forem atendidas.
- A versão de instalação manual gratuita solicita autorização de administrador uma vez para cada processo Governor quando a troca automática é ativada pela primeira vez; após a autorização bem-sucedida, o inserimento de senha não é necessário para a troca automática durante esta execução, e ela se torna inválida após desativar o Governor.
- A liberação notariada registra o Helper raiz embutido por meio de `SMAppService` na primeira ativação; após o administrador aprovar isso uma vez em "Itens de Login", o bloqueio/desbloqueio da tela, reinicialização da aplicação ao sair e as ativações subsequentes não exigirão mais entrada da senha do administrador.

## Regras de comutação padrão

| Cena | Resultado |
|---|---|
| CPU > 60% | Alta Potência; use Automático quando o ambiente atual não o suporte |
| CPU ≤ 60%, alcance o tempo de inatividade definido | Baixa Potência |
| CPU ≤ 60%, o usuário ainda está operando | Automático |
| O usuário altera manualmente o modo do sistema | Padrão: continuar a automação; quando "Pausar automação após troca manual" estiver ativado, pausar e aguardar o usuário clicar em "Reiniciar automação" |
| Permissão, leitura ou troca falhou | Parar de escrever adicionalmente e exibir o motivo na barra de menu |

O tempo de espera padrão por inatividade contínua é de 5 minutos. Quando ativo, a detecção é realizada por padrão a cada 5 segundos; quando o dispositivo está inativo, a detecção é realizada por padrão a cada 1 segundo; o intervalo de detecção varia de 100 milissegundos a 3600 segundos. A recuperação de brilho está ativada por padrão, e o tempo de espera é de 0 milissegundos por padrão; você pode inserir um valor de 0–1000 milissegundos.

## Requisitos do Sistema

- macOS 13 ou posterior
- Macs que suportam a interface de modo de energia `pmset` (a disponibilidade de Alto Desempenho é detectada em tempo real pelo sistema)
- Swift 6.2 ou posterior (quando compilado a partir do código-fonte)
- A versão de instalação manual gratuita requer uma conta de administrador local para ativar a troca automática; a autorização é necessária novamente toda vez que o Governor é reaberto
- Para ativar o Helper raiz persistente, um aplicativo deve ser assinado com Developer ID e notariado pela Apple; o administrador só precisa aprovar uma vez em "Itens de Entrada" durante o registro inicial

## Construir a partir do código-fonte

Governor é um aplicativo de barra de menu SwiftUI gerenciado pelo Swift Package Manager. Executar o script unificado parará o processo antigo, compilará, gerará `dist/Governor.app`, aplicará assinaturas de desenvolvimento ad-hoc e iniciará-o; este pacote de aplicativo local não é adequado para upload ou distribuição:

```bash
./script/build_and_run.sh
```

Apenas construa e valide pacotes de aplicações de desenvolvimento local:

```bash
./script/build_and_run.sh --bundle-only
```

Construir, iniciar e verificar processo e assinatura:

```bash
./script/build_and_run.sh --verify
```

Modo Debug e Log:

```bash
./script/build_and_run.sh --debug
./script/build_and_run.sh --logs
./script/build_and_run.sh --telemetry
```

Para garantir que as preferências e contêineres de aplicativos de versões mais antigas dos usuários sejam mantidas após a atualização, o ID do bundle do pacote gerado continua a usar `com.ella.MacPower`; todos os nomes de aplicativos visíveis, nomes binários e nomes de recursos de lançamento são Governor.

Ao atualizar do MacPower, primeiro feche o aplicativo antigo e mova `/Applications/MacPower.app` para a Lixeira, depois instale `Governor.app`; não permita que ambos os aplicativos permaneçam armazenados ou rodem simultaneamente. O Governor continuará a ler as preferências existentes.

## Teste

```bash
./script/run_tests.sh
```

Cobertura de testes das fronteiras de decisão, janela de CPU de 15 segundos, pausas opcionais após modificação manual, terminação em caso de falha, recuperação de modo e brilho, proteção contra troca concorrente, persistência de idioma, máquina de estado inicial `SMAppService` de registro, e todas as tabelas de permissões `pmset` para o Helper raiz. As dependências do sistema são substituídas por duplos de teste durante o teste; os testes não solicitam autorização real do administrador, colocam a máquina local em suspensão, reiniciam, desligam, saem da sessão ou desconectam-se da rede, nem registram ou iniciam o verdadeiro Helper raiz. O script de lançamento verifica o layout do bundle assinado do daemon, a descompressão e montagem DMG/ZIP, assinaturas e SHA-256.

## Pacote de Instalação Manual Gratuito (NÃO VERIFICADO)

Quando não há adesão ao Apple Developer Program, um DMG de arrastar e instalar e um ZIP de backup podem ser gerados com o `UNNOTARIZED` claramente marcado:

```bash
./script/package_test_release.sh
```

O script é construído no modo Release e aplica assinaturas ad hoc, confirmando que o Gatekeeper não o tratará por engano como uma distribuição confiável; o DMG contém `Governor.app`, um atalho de instalação de arrastar e soltar que aponta para `/Applications`, e instruções de segurança. Quando a troca automática for ativada pela primeira vez, o macOS solicitará autorização de administrador; a autorização é mantida apenas dentro do processo Governor atual e deve ser reautorizada após sair. Exemplo de saída em uma máquina Apple Silicon atual é:

- `release/Governor-v0.2.3-UNNOTARIZED-macOS-arm64.dmg`
- `release/Governor-v0.2.3-UNNOTARIZED-macOS-arm64.dmg.sha256`
- `release/Governor-v0.2.3-UNNOTARIZED-macOS.zip`
- `release/Governor-v0.2.3-UNNOTARIZED-macOS.zip.sha256`

Primeiro verifique o SHA-256, depois abra o DMG e arraste `Governor.app` para `Applications`. A primeira abertura será bloqueada pelo macOS; somente quando você confirmar que a fonte de download e o valor de verificação são confiáveis é que poderá selecionar "Ainda Aberto" em "Configurações do Sistema → Privacidade e Segurança". Essa aprovação manual adiciona apenas uma exceção ao Mac atual e não pode substituir a assinatura do Developer ID ou a certificação da Apple.

Coloque o DMG, o ZIP e o arquivo correspondente `.sha256` no mesmo diretório e execute:

```bash
cd release
shasum -a 256 -c Governor-v0.2.3-UNNOTARIZED-macOS-arm64.dmg.sha256
shasum -a 256 -c Governor-v0.2.3-UNNOTARIZED-macOS.zip.sha256
```

SHA-256 é usado apenas para detectar corrupção de transmissão ou alterações de arquivo e não pode verificar a identidade do publisher. O pacote de instalação manual `UNNOTARIZED` não deve ser descrito como uma versão oficial "assinada", "notariada", "Developer ID trusted", "confiada por Gatekeeper" ou "Helper de privilégios registrado". Este bridge de autorização de sessão depende da API obsoleta da Apple, que pode ser removida em versões futuras do macOS; não remova o atributo de quarentena pelo Terminal nem desative globalmente Gatekeeper — somente após verificar a fonte e SHA-256, configure o sistema para criar uma exceção "ainda aberta" para este aplicativo.

## Assinatura e notarização de uma liberação do Auxiliar

`script/package_release.sh` é um passo obrigatório para o Helper persistente v0.2.3, e não uma procedura cosmética opcional. Somente após todos os passos — assinatura do ID do desenvolvedor, certificação Apple, vinculação e verificação do Gatekeeper — serem concluídos, `SMAppService` pode registrar o daemon raiz; o aplicativo ainda pode ser distribuído gratuitamente, mas o mantenedor deve possuir essas credenciais Apple. Não se trata de uma declaração de confiança no ativo GitHub `UNNOTARIZED`.

```bash
export GOVERNOR_SIGNING_IDENTITY='Developer ID Application: Your Name (TEAMID)'
export GOVERNOR_EXPECTED_TEAM_ID='TEAMID'
export GOVERNOR_NOTARY_PROFILE='governor-notary'
./script/package_release.sh
```

Este processo opcional construirá e verificará o ID da Equipe, enviará a notarização, vinculará documentos e executará a avaliação Gatekeeper, e posteriormente gerará:

- `release/Governor-v0.2.3-macOS.zip`
- `release/Governor-v0.2.3-macOS.zip.sha256`

O arquivo SHA-256 é usado apenas para verificações de integridade de transmissão e não pode comprovar a identidade do editor. Para o processo detalhado de manutenção, consulte [RELEASING.md](RELEASING.md).

## Permissões e Limites de Segurança

O Governor, apenas no lado do aplicativo, executa consultas fixas de leitura somente `pmset -g`. A versão de instalação manual gratuita, após o usuário ativar explicitamente a troca automática, utiliza uma ponte de autorização de nível de sessão para executar a tabela de permissões de enumeração para o caminho fixo `/usr/bin/pmset`; ela não aceita shells, caminhos executáveis, ambientes, comandos arbitrários ou parâmetros, e encerra a autorização ao final do processo. Este caminho compatível utiliza a API obsoleta da Apple e só pode ser usado como uma solução de instalação manual claramente marcada.

Na versão assinada pelo ID do desenvolvedor e notariada, apenas o seguinte componente pode alterar as configurações de energia: um Helper raiz registrado por meio de `SMAppService`. O Helper expõe apenas um método XPC, cujo input são três enumerações inteiras que representam fonte de energia, modo e estilo de controle; ele gera sua própria tabela de licenças fixa, limpa o ambiente do subprocesso, não possui shell, caminhos, ambiente, comandos ou qualquer entrada de parâmetro; solicitações e respostas usam a lista de permissões `NSSecureCoding`.

Quando a restauração de brilho está ativada, essa funcionalidade aplica-se apenas à tela integrada dentro do sistema e analisa dinamicamente a interface de brilho `DisplayServices` do macOS dentro do processo local; não requer privilégios de administrador. Quando a interface não está disponível ou a tela não a suporta, ela ignora a operação de forma segura, sem afetar a troca de modo de energia.

Para o aplicativo oficial e o Helper, o uso bidirecional de XPC requer assinatura de código: o daemon aceita conexões somente para o identificador do aplicativo especificado e ID de Equipe, e o aplicativo se conecta somente ao serviço Mach do identificador do Helper especificado e ID de Equipe. Quando ativado explicitamente pela primeira vez e se o daemon não estiver registrado, o aplicativo chama `SMAppService.register()` apenas uma vez; quando a aprovação é necessária, a automação é interrompida e é fornecida a opção "Abrir configurações de login" — a senha de administrador nunca será solicitada novamente durante temporizador, repetição de tentativa em caso de falha, bloqueio/desbloqueio de tela ou reinício do aplicativo.

## Limitações conhecidas

- Suporta apenas macOS 13 e versões posteriores.
- `dist/Governor.app` construído a partir de código-fonte, e a instalação manual gratuita de arquivos DMG e ZIP são pacotes ad-hoc que não são verificados pela Apple e exigem permissão manual do usuário para a primeira abertura; eles não podem registrar o Helper raiz `SMAppService`, mas podem solicitar autorização de administrador quando a troca automática estiver ativada pela primeira vez em cada processo.
- High Power é opcional apenas quando o sistema realmente relata suporte.
- A recuperação de brilho atualmente abrange apenas telas integradas; o brilho DDC/CI para monitores externos não está coberto na versão inicial.
- A versão inicial não possui regras de porcentagem de bateria, regras por aplicativo, planos agendados, notificações, recursos de aprendizado ou uma interface de diagnóstico avançada.
- Aplicativos da barra de menu usam a política de ativação `.accessory`, não exibem ícones do Dock nem a janela principal.

## Estrutura do Projeto

```text
Sources/Governor/               Aplicativo da barra de menus, serviços e interface
Sources/GovernorCore/           Lógica de automação e coordenação
Sources/GovernorHelperSupport/  Contrato XPC e comandos pmset permitidos para root
Sources/GovernorPowerHelper/    Serviço XPC como root limitado aos comandos permitidos
Tests/                          Testes do núcleo e dos serviços
Resources/                      Ícone do aplicativo
script/                         Scripts de compilação, teste e empacotamento
VERSION                         Versão, número da compilação e tag
RELEASING.md                    Instalação manual e notarização opcional
```

## Versão

- Versão atual: `0.2.3` (build `7`)
- Tag de lançamento: `v0.2.3`
- Nome da versão: **Correção de ajuda ao passar o cursor sobre configurações**

## Licença de Código Aberto

Este projeto é de código aberto sob a [Licença MIT](LICENSE).
