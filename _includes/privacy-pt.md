# Política de Privacidade

Esta política explica como o **It Is Done** (o "App"), operado pela **Ring** (empresa individual representada por Yuseung Jang, "nós"), trata as suas informações.

Data de vigência: **2026-12-23** (versão anterior: 2026-12-19)

## 1. Resumo

- O App **não tem cadastro nem login.** Não coletamos seu e-mail, número de telefone, localização, contatos ou fotos. O nome que você informa no App nunca sai do aparelho. Única exceção: se você escrever em uma resposta um marcador como “(meu nome)”, o App coloca o seu nome ali, e esse texto da cena é enviado como descrito no item 1 abaixo.
- Sua afirmação, seu nome, sua cena, o áudio da sua cena e seus registros diários ficam **armazenados no seu iPhone.** Não mantemos cópia em nenhum servidor. (Se o Backup do iCloud estiver ativado, esses dados entram no seu backup da Apple.)
- Os dados só saem do seu aparelho em dois casos, e apenas quando você escolhe:
  1. **Escrever sua cena e ouvi-la em voz.** Só se você tocar em **Sim, leia para mim**: suas respostas iniciais (nunca seu nome) passam pelo nosso servidor intermediário e chegam à API Claude da Anthropic, que escreve as perguntas de acompanhamento, sua cena e a afirmação de uma frase que você vai dizer todo dia. Se suas respostas mencionarem outras pessoas pelo nome, esses nomes também são enviados; uma palavra como “mãe” ou “uma amiga” funciona do mesmo jeito. Depois, o texto da cena vai para a Typecast, um serviço de síntese de voz operado pela Neosapience, para criar a voz. A partir daqui, "texto da cena" significa a cena e a afirmação. Se você tocar em **Não enviar, vou escrever minha frase**, nada sai do seu aparelho: você mesmo escreve uma frase e, se quiser, grava com a sua voz. As gravações da sua voz feitas no App (nesse momento ou depois) ficam no seu iPhone e nunca são enviadas. O App só pede acesso ao microfone quando você inicia uma gravação pela primeira vez, e você pode apagar a gravação em Ajustes. As gravações de orientação incluídas no App são apenas reproduzidas no seu aparelho.
  2. **Backups que você exporta.** Em **Ajustes > Exportar / importar backup**, a exportação cria um único arquivo com sua cena, seus registros e o áudio, e a planilha de compartilhamento o envia para onde você escolher (Arquivos, AirDrop, Mail etc.). Nós nunca recebemos esse arquivo.
- Não usamos SDKs de publicidade nem a Transparência no Rastreamento de Apps (App Tracking Transparency), e não rastreamos você em apps ou sites de outras empresas.
- **Dados de uso anônimos e relatórios de erro** só são enviados **se você tocar em Permitir** no App. Se você recusar, todos os recursos e compras funcionam exatamente do mesmo jeito.
- Os dados de uso anônimos nunca incluem o que você digita nem o conteúdo das suas respostas iniciais. Alguns eventos trazem apenas um valor sim/não (por exemplo, se uma palavra de exemplo em cinza acabou entrando na sua resposta) ou uma faixa de tamanho (por exemplo, o tamanho de uma cena reescrita).

## 2. O que tratamos e por quê

| Categoria | Dados | Finalidade | Quando |
|---|---|---|---|
| Dados de uso anônimos | Um ID anônimo aleatório; um conjunto fixo de eventos (como o avanço nas etapas iniciais e a visualização da tela de compra) e seus valores (como número da etapa, valores sim/não, faixas de tamanho, produto comprado, preço e moeda); versão do app; tipo de aparelho e versão do sistema; idioma; país/cidade aproximados a partir do endereço IP | Descobrir onde as pessoas travam e melhorar o App | **Só com o seu consentimento** |
| Relatórios de erro | Nome e mensagem do erro (só o nome, se a mensagem for longa ou puder conter o que você digitou), local no código, versão do app e do sistema | Encontrar e corrigir travamentos e bugs | **Só com o seu consentimento** |
| Status de compra | ID anônimo de comprador; histórico de compras e assinaturas (produto, período, teste, status de renovação/cancelamento); país da loja | Liberar o que você comprou e restaurar compras | Quando você compra ou restaura (independentemente da chave de consentimento) |
| E-mail de suporte | Seu endereço de e-mail e sua mensagem, além da versão e build do app, versão do iOS, modelo do aparelho e idioma adicionados ao final do e-mail | Responder à sua mensagem | Quando você nos escreve em Ajustes > Fale conosco |
| Escrita da cena | Suas respostas iniciais (o que você deseja, a primeira coisa que quer fazer quando acontecer, as palavras de sentimento que você escolhe, suas primeiras palavras quando acontecer, suas respostas às perguntas de acompanhamento e a pessoa que ficaria mais feliz (como você a chama, por ex. “Mãe”) com as palavras que você ouve dela; nunca seu nome), idioma, um ID aleatório do aparelho usado para o limite diário, seu endereço IP | Escrever as perguntas de acompanhamento, sua cena e sua afirmação diária de uma frase | **Só se você permitir** no App, enquanto responde no início e quando a cena é criada |
| Voz da cena | O texto da cena, o idioma, um ID aleatório do aparelho usado para o limite diário, seu endereço IP | Transformar sua cena em um arquivo de áudio salvo no seu aparelho | **Só se você permitir** no App, quando a cena é criada pela primeira vez ou muda |

- Os dados de pagamento (como números de cartão) são tratados pela Apple. Nós nunca os recebemos.
- O arquivo de backup é criado no seu aparelho e só vai para onde você o enviar, então não o tratamos. Ele contém suas próprias palavras e seu áudio; guarde-o como guardaria um documento pessoal.
- Não tentamos identificar você pessoalmente a partir desses dados.

## 3. Prestadores de serviço e transferência internacional

Usamos os prestadores de serviço abaixo. Cada um protege seus dados conforme a própria política de privacidade e os próprios termos contratuais (como um acordo de tratamento de dados).

| Destinatário | Finalidade | Dados | Local · momento · forma | Retenção |
|---|---|---|---|---|
| PostHog, Inc. | Armazenar e analisar dados de uso anônimos e erros | Dados de uso e relatórios de erro (seção 2) | Estados Unidos · enquanto você usa o App · pela internet, com criptografia | Seção 4 |
| RevenueCat, Inc. | Verificar e restaurar o status de compra | Status de compra (seção 2) | Estados Unidos · quando você compra ou restaura · pela internet, com criptografia | Seção 4 |
| Apple Inc. | Pagamentos, distribuição do app, pedido de avaliação | Dados de pagamento e assinatura (vinculados à sua Conta Apple) | Estados Unidos e outros países · quando você paga · sistema de pagamento da Apple | Conforme a política da Apple |
| Google LLC (Gmail) | Receber e-mails de suporte | E-mail de suporte (seção 2) | Estados Unidos e outros países · quando você nos escreve · e-mail | Seção 4 |
| Anthropic, PBC (API Claude) | Escrever as perguntas de acompanhamento, o texto da cena e a afirmação | Respostas iniciais (seção 2, nunca seu nome), idioma | Estados Unidos e outros países · quando perguntas ou uma cena são criadas · pela internet, com criptografia | Excluídas em até 30 dias (seção 4) |
| Neosapience, Inc. (Typecast) | Sintetizar voz a partir do texto da sua cena | Texto da cena, idioma | República da Coreia e outros países · quando a voz de uma cena é criada · pela internet, com criptografia | Conforme a política da Typecast |
| Cloudflare, Inc. | Servidor intermediário entre o App e a Anthropic e a Typecast (operado por nós), limite diário | Respostas iniciais e texto da cena (repassados, não armazenados); hashes unidirecionais do ID aleatório do aparelho e do IP com a contagem do dia | Estados Unidos e outros países · quando perguntas, uma cena ou a voz de uma cena são criadas · pela internet, com criptografia | Contagens: 2 dias |

- Políticas desses prestadores: PostHog <https://posthog.com/privacy>, RevenueCat <https://www.revenuecat.com/privacy>, Apple <https://www.apple.com/legal/privacy/>, Google <https://policies.google.com/privacy>, Anthropic <https://privacy.claude.com/en/articles/7996866>, Typecast <https://typecast.ai>, Cloudflare <https://www.cloudflare.com/privacypolicy/>
- Nosso servidor intermediário não registra nem armazena suas respostas ou o texto da sua cena; apenas os repassa à Anthropic e à Typecast. A cena e o áudio que voltam ficam salvos apenas no seu iPhone.
- Para que esses dados não saiam do seu aparelho, desative em Ajustes a chave de dados de uso e a chave de voz. O status de compra é necessário para os recursos pagos.

## 4. Retenção e exclusão

- Dados de uso anônimos e relatórios de erro: mantidos por **1 ano** e depois excluídos automaticamente no PostHog.
- Status de compra: mantido enquanto sua compra ou assinatura estiver ativa e pelo prazo exigido por lei (por exemplo, 5 anos para registros de pagamento segundo a lei coreana de proteção ao consumidor).
- E-mails de suporte: mantidos por **1 ano** após a nossa resposta e depois excluídos.
- Respostas iniciais e texto da cena: não são mantidos por nós nem pelo servidor intermediário. Por padrão, a Anthropic exclui automaticamente as entradas e saídas da API **em até 30 dias** e não as usa para treinar seus modelos (conteúdo que os sistemas automáticos dela marcarem como violação da Política de Uso pode ser mantido por até 2 anos, e por mais tempo quando a lei exigir). A Typecast segue a própria política. As contagens diárias (valores em hash) são excluídas automaticamente após **2 dias**.
- Os dados no seu aparelho (afirmação, cena, registros, arquivos de áudio, gravações da sua voz, escolhas de consentimento) são apagados quando você exclui o App. Um arquivo de backup que você exportou continua onde você o salvou até que você o apague.
- Forma de exclusão: arquivos eletrônicos são apagados de modo que não possam ser recuperados. Não mantemos registros em papel.

## 5. Retirada do consentimento e seus direitos

- **Dados de uso:** no App, vá em **Ajustes > Enviar dados de uso anônimos** e desative. O envio para na hora. Ative de novo para retomar. Tudo, inclusive as compras, funciona igual nos dois casos.
- **Escrita e voz da cena:** no App, vá em **Ajustes > Voz > Criar uma versão falada** e desative. A partir daí, suas respostas e o texto da sua cena não são enviados; uma cena nova é criada no aparelho e aparece como texto, sem voz. Tudo, inclusive as compras, funciona igual.
- Você pode pedir acesso, correção, exclusão ou restrição do tratamento dos seus dados por e-mail (seção 7). Responderemos sem demora (em até 10 dias). Como os dados ficam guardados apenas sob um ID anônimo aleatório, talvez não consigamos encontrar dados que não possamos vincular a você. Excluir o App remove o ID anônimo do seu aparelho, então os dados futuros não ficam vinculados aos anteriores.
- O cancelamento e o reembolso de assinaturas são feitos pela Apple (Ajustes do iPhone > Conta Apple > Assinaturas, ou Ajustes > Gerenciar assinatura no App; reembolsos em <https://reportaproblem.apple.com>).

## 6. Cookies, crianças, segurança

- O App não usa cookies. Os dados de uso são agrupados por um ID aleatório criado no seu aparelho e não são enviados se você recusar.
- O App não é direcionado a menores de 14 anos (ou da idade mínima no seu país), e não coletamos intencionalmente dados deles.
- Segurança: transmissão criptografada (HTTPS), acesso com privilégio mínimo e autenticação de dois fatores nas contas dos prestadores, e coleta apenas do que é necessário.

## 7. Contato

- Responsável pela privacidade: Yuseung Jang, representante
- E-mail: <tomokijang30@gmail.com>
- Operadora: Ring (empresa individual) · Representante: Yuseung Jang

## 8. Alterações

Se alterarmos esta política, publicaremos a nova versão nesta página com a data de vigência. Em mudanças importantes, como a coleta de novos tipos de dados, avisaremos com pelo menos 7 dias de antecedência.
