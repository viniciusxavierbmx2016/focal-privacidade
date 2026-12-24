# Política de Privacidade do Focal

[English](en/) · [Español](es/)

Última atualização: 24 de dezembro de 2026

Esta política explica quais dados o Focal usa, para quê, e o que você pode fazer. O responsável pelo Focal é Vinicius Ribeiro. Contato: viniciusxavierbmx2016@gmail.com.

## 1. Suas fotos ficam no seu iPhone

Para usar o Focal você não precisa de conta. Fotos, edições e filtros são processados e guardados só no seu iPhone. Nada disso é enviado para nós nem para ninguém. A conta do Focal é opcional e serve só para liberar no app o Pro comprado pelo site (seção 5).

A câmera é usada para tirar fotos. A biblioteca de Fotos é usada só quando você pede, para importar ou salvar uma foto.

Se o backup do seu iPhone estiver ligado (iCloud ou computador), os dados do Focal entram nele, como os de qualquer app. Esse backup é da sua conta Apple, e nós não temos acesso a ele.

## 2. O que sai do iPhone pelo kit da Meta (a partir da versão 1.3)

Usamos o kit de medição da Meta (Facebook SDK) para saber quais anúncios trouxeram pessoas até o Focal. Ele envia para a Meta:

- quando o app é instalado e aberto;
- quando um teste grátis começa e quando acontece o primeiro pagamento de uma assinatura: valor, moeda, produto, plano (mensal, anual ou anual parcelado) e tipo de oferta. Desde a versão 1.6.1, o primeiro pagamento das assinaturas começadas no app a partir dessa versão vai pelo servidor do Focal (seção 3), e não pelo kit; as de antes e as feitas fora do app seguem pelo kit. O kit não envia renovações;
- informações técnicas do aparelho (por exemplo modelo, versão do iOS, idioma e fuso horário), relatórios de falha do próprio kit, o endereço IP e um identificador anônimo criado pelo próprio kit da Meta;
- o identificador de publicidade da Apple (IDFA), só se você tocar em "Permitir" no aviso de rastreamento.

Nunca enviamos fotos, edições, nome, e-mail, contatos ou localização precisa.

## 3. O servidor do Focal: medição das assinaturas

O Focal tem um servidor próprio, só para saber quais anúncios levam a assinaturas. A Apple avisa esse servidor dos eventos de todas as assinaturas do Focal. Desde a versão 1.6.1, o app também manda a ele um cadastro logo depois da compra (ou na próxima abertura, se faltar rede). Com os dois, o servidor envia à Meta o primeiro pagamento e as renovações das assinaturas começadas no app a partir dessa versão. Das outras assinaturas, o servidor guarda só o número de cada aviso da Apple e a hora em que chegou, por 40 dias, sem nada que as ligue a você.

O servidor guarda:

- o número da transação da Apple, o plano, o valor, a moeda, o tipo de oferta, se é uma compra de teste, as datas e, se houver, o registro de reembolso;
- uma etiqueta aleatória criada a cada compra, sem nome nem e-mail, que liga o aviso da Apple ao cadastro;
- o identificador anônimo do kit da Meta e a sua resposta ao pedido de rastreamento;
- o IDFA, só se você tocou em "Permitir", e por no máximo duas horas;
- informações técnicas do aparelho (por exemplo modelo, versão do iOS, idioma e fuso horário). As completas, só com o "Permitir" e por no máximo duas horas; depois disso, ou sem o "Permitir", só a versão do app e a do iOS.

A cada cobrança, o servidor manda à Meta: se é o primeiro pagamento ou uma renovação, o valor, a moeda, o plano, o tipo de oferta, a data, se é uma compra de teste da Apple, o número da transação (para a mesma cobrança não contar duas vezes), o identificador anônimo do kit e as informações do aparelho. O IDFA, a permissão de rastreamento e as informações completas do aparelho vão só com um pagamento feito na hora da compra. O fim do teste grátis e as renovações vão sem eles, como se o rastreamento não tivesse sido permitido, porque você pode mudar essa escolha nos Ajustes depois. A etiqueta da compra e o endereço IP não vão à Meta.

O identificador anônimo e o IDFA ficam guardados cifrados. O servidor não recebe fotos, edições, nome, e-mail, contatos nem localização precisa. Como qualquer site, ele recebe o endereço IP de cada acesso e o usa só para limitar o número de acessos por minuto: o IP não fica guardado no banco e não vai à Meta.

## 4. O site focalpro.com.br

Na página em português do site, o Meta Pixel carrega em toda visita, para saber de qual anúncio veio a visita, se você tocou no botão da App Store e se enviou o formulário antes do checkout (seção 5). Para isso, o site guarda no seu navegador:

- um id próprio do visitante: um código aleatório no cookie `focal_v`, do focalpro.com.br, por até 400 dias. Ele liga as visitas do mesmo navegador, sem dizer quem você é;
- a origem da visita: o código do anúncio ou da campanha e as etiquetas utm do link, e o identificador do clique da Meta (fbclid);
- os cookies `_fbp` e `_fbc`, da Meta, por até 90 dias.

A cada visita, o pixel e o servidor de contas (seção 5) mandam o evento à Meta com o endereço IP, o navegador, a página, os identificadores do clique (fbp, fbc e fbclid) e o id do visitante só como resumo criptográfico. Das visitas, o servidor guarda só quantas houve por dia e por anúncio. O toque no checkout não vai à Meta: só fica guardado no servidor de contas.

Se você não quiser, toque em "Recusar" no aviso de cookies, ou depois em "Cookies", no rodapé do site. Dali em diante, neste navegador, o pixel não carrega, o site não manda mais nada à Meta nem ao servidor de contas, e os cookies acima são apagados. O que saiu antes do "Recusar" fica com a Meta, pelo prazo dela. Nas páginas em inglês e em espanhol do site, o pixel só carrega, e o site só guarda o que está acima, se você tocar em "Aceitar".

O site também soma quantos toques cada anúncio recebeu no botão da App Store, sem cookies e sem guardar seu IP ou qualquer dado que identifique você. O link para a App Store leva uma etiqueta da campanha, que a Apple usa para nos mostrar números somados, sem identificar você.

## 5. Compra pelo site e conta do Focal

Você pode assinar o Focal Pro pelo site, com o pagamento feito pela ApplyFy, ou pela Hotmart nas páginas em inglês e em espanhol, e entrar numa conta do Focal no app. A conta existe só para isso: liberar no app o Pro comprado fora da App Store. Quem assina pela App Store continua sem precisar de conta.

Na página em português do site, antes do checkout, um formulário pede o seu nome, e-mail, telefone (WhatsApp) e CPF. Com eles, o checkout da ApplyFy chega preenchido. Eles servem também para ligar o seu teste grátis ao anúncio que trouxe você e para falarmos com você sobre o acesso ao Pro. O servidor de contas guarda o nome, o e-mail e o telefone cifrados. Para achar a compra certa, guarda também um resumo criptográfico do e-mail, do telefone e do CPF, feito com uma chave secreta. O CPF só fica assim, nunca em texto. Do toque no checkout e do formulário, o servidor também guarda o plano escolhido, a página, a origem da visita, os identificadores do clique e o id do visitante, e ainda o endereço IP e o navegador, cifrados e só por 30 dias. No formulário há uma caixa, desmarcada, para receber novidades por e-mail: só mandamos novidades se você marcar.

Quando você compra pelo site, a ApplyFy processa o pagamento (nós não vemos seu cartão) e avisa o servidor de contas do Focal (conta.focalpro.com.br), que guarda:

- seu nome, e-mail e telefone, como informados na compra, cifrados;
- o plano, o valor, o desconto, o cupom, a forma de pagamento, as datas e a situação da assinatura (em teste, ativa, cancelada, reembolsada);
- de onde veio a compra: as etiquetas da campanha no link (por exemplo o código de um parceiro) e, se você chegou por um anúncio da Meta, os identificadores desse clique, cifrados;
- se você aceitou receber e-mails de novidades.

Nas páginas em inglês e em espanhol, quem processa o pagamento é a Hotmart. Nós também não vemos seu cartão. Do que ela nos avisa, o servidor de contas guarda o seu nome e e-mail, cifrados; o plano, o valor, a moeda, o país da compra, as datas e a situação da assinatura; e o código do anúncio e o identificador do toque que vão no link do checkout. O seu telefone e documento não são guardados.

Quando você envia o formulário, quando o teste grátis de 7 dias começa e no primeiro pagamento de cada assinatura, o site e o servidor de contas avisam a Meta, para medir os nossos anúncios. As renovações não vão. Vão junto: o seu e-mail, telefone e nome, só como resumos criptográficos, que a Meta compara com os dela para saber se um anúncio trouxe você; o país; o endereço IP e o navegador usados no site; os identificadores do clique no anúncio (fbp, fbc e fbclid), se você chegou por um; o id do visitante, também em resumo; o endereço da página, sem nenhum dado seu; a data; e, no primeiro pagamento, o valor e a moeda. O site e os servidores do Focal nunca mandam à Meta o seu CPF nem os outros dados do pagamento. O "Recusar" do site (seção 4) desliga os avisos do site, o do formulário inclusive. Os do teste grátis e do primeiro pagamento partem do servidor de contas, com os dados da compra; para se opor a eles, escreva para o e-mail do topo.

Para entrar na conta pelo app, você escolhe Apple, Google ou e-mail com código. Da Apple ou do Google recebemos um identificador da sua conta e o seu e-mail (a Apple pode mandar um endereço que esconde o seu). O identificador fica guardado só como um resumo criptográfico, que não se desfaz, e o e-mail, cifrado. Para mandar o link "Ativar meu Focal" e os códigos de entrada, usamos o serviço de e-mail Resend. Quando você entra na conta, guardamos também o modelo do seu iPhone, para mostrar a lista de aparelhos conectados. Ele é apagado junto com a conta. Só o responsável pelo Focal acessa esses dados, por um painel com login, e cada acesso fica registrado.

Você pode apagar a conta a qualquer momento no app, em Ajustes → Apagar conta. Isso apaga seu nome, e-mail, telefone, sessões e a ligação com a Apple ou o Google; se você entrou com a Apple, também pedimos à Apple que desfaça a ligação. Os registros das vendas (o número da venda na ApplyFy ou na Hotmart, o plano, o valor, o cupom e as datas) ficam, sem seu nome, e-mail ou telefone, para a contabilidade. Apagar a conta não cancela a assinatura: para cancelar, use o link que a ApplyFy manda no e-mail da compra, cancele na sua conta da Hotmart se comprou por ela, ou escreva para o e-mail do topo.

## 6. Para que usamos

Para saber quais anúncios funcionam e melhorar os nossos anúncios, e para a compra pelo site: preencher o checkout com os dados do formulário, falar com você sobre o acesso, liberar o Pro no app, mandar o link de ativação e os códigos de entrada. E-mails de novidades, só se você marcou que aceita. Não vendemos seus dados e não mostramos anúncios dentro do Focal.

## 7. Rastreamento: a escolha é sua

Ao abrir o Focal pela primeira vez, o iPhone pode perguntar se você permite o rastreamento.

- Se você tocar em "Permitir", o IDFA vai junto com os eventos do kit e com o primeiro pagamento mandado na hora da compra, e a Meta pode ligar esses dados a dados de outros apps e sites para medir anúncios.
- Se você recusar, o IDFA não é enviado. Os eventos continuam indo sem ele, e a Meta recebe a informação de que você não permitiu o rastreamento.

Você pode mudar isso a qualquer momento em Ajustes do iPhone → Privacidade e Segurança → Rastreamento. O servidor do Focal só usa o IDFA e as informações completas do aparelho na hora da compra, então desligar o rastreamento vale também para as cobranças seguintes.

## 8. Com quem compartilhamos

- Meta Platforms, pelo kit de medição, pelos servidores do Focal e, no site, pelo Meta Pixel (seção 4). O uso que a Meta faz dos dados segue a política dela: https://www.facebook.com/privacy/policy
- Apple: assinaturas são feitas pela App Store. Os dados de pagamento ficam com a Apple, e nós não vemos seu cartão.
- ApplyFy, que processa os pagamentos feitos pelo site e nos avisa de cada compra. O uso que a ApplyFy faz dos dados da compra segue a política dela.
- Hotmart, que processa os pagamentos feitos nas páginas em inglês e em espanhol do site e nos avisa de cada compra. O uso que a Hotmart faz dos dados da compra segue a política dela.
- Resend, que envia os e-mails da conta (o link de ativação e os códigos de entrada).
- Apple e Google, quando você entra na conta com eles: eles ficam sabendo que você entrou no Focal.
- Cloudflare, que hospeda os servidores do Focal e guarda os dados deles em nosso nome.

Não compartilhamos com mais ninguém. Os dados dos servidores ficam guardados fora do Brasil, na Cloudflare, e os enviados à Meta também podem ser tratados fora do Brasil, conforme os termos de proteção de dados de cada uma.

## 9. Por quanto tempo

No iPhone, os dados ficam até você apagar a foto ou o app. Fotos apagadas vão para a lixeira do Focal e somem de vez depois de 30 dias. Apagar o app apaga tudo o que está nele.

Na Meta, os dados ficam pelo prazo definido pela Meta. Apagar o app não apaga o que a Meta já recebeu.

No servidor do Focal, cada dado fica por 13 meses depois do último uso (o último envio à Meta, ou o cadastro, se nenhuma cobrança vier), e depois é apagado sozinho; o IDFA e as informações completas do aparelho, por no máximo duas horas. Apagar o app não apaga o que o servidor já recebeu. Para pedir que apaguemos antes, escreva para o e-mail do topo com o número do pedido (Order ID) que aparece no recibo da Apple.

No servidor de contas, os dados da conta ficam enquanto ela existir: até você apagar a conta no app ou pedir que apaguemos. Os do toque no checkout e do formulário de quem começou o teste grátis ficam como os da compra: enquanto a conta existir, ou até você pedir que apaguemos. De quem não começou o teste, o formulário, o toque no checkout e o registro do pedido aberto no checkout são apagados sozinhos depois de 90 dias. A exceção: se você marcou a caixa das novidades, o seu cadastro fica até você sair da lista, pelo link que vai em cada e-mail de novidades ou pedindo pelo e-mail do topo; depois disso, apagamos em até 90 dias. O endereço IP e o navegador são apagados sozinhos depois de 30 dias. Os avisos de pagamento recebidos da ApplyFy ficam cifrados por 40 dias, e uma sessão do app sem uso some depois de 90 dias.

## 10. Base legal (LGPD)

- Rastreamento com o IDFA: o seu consentimento (o "Permitir").
- Na página em português do site, o Meta Pixel, o id do visitante, a origem da visita e os eventos mandados à Meta: o nosso legítimo interesse em medir os nossos anúncios, com o "Recusar" sempre à mão (seção 4). Nas páginas em inglês e em espanhol: o seu consentimento (o "Aceitar").
- Medição sem o IDFA, no app e no servidor: o nosso legítimo interesse em medir os nossos anúncios, com o mínimo de dados.
- Assinaturas, compra pelo site, conta do Focal e o formulário antes do checkout, para preencher o checkout e para o contato sobre o acesso: a execução do contrato e dos passos que vêm antes dele, a seu pedido.
- E-mails de novidades: o seu consentimento (a caixa marcada no formulário do site ou na compra).
- A origem da compra pelo site, os identificadores do clique no anúncio, a ligação do formulário e do teste grátis ao anúncio, e os avisos do formulário, do teste grátis e do primeiro pagamento à Meta (com o e-mail, o telefone e o nome em resumo criptográfico, o IP e o navegador): o nosso legítimo interesse em medir os nossos anúncios.

## 11. Seus direitos

Pela LGPD, você pode pedir confirmação, acesso, correção, eliminação, informação sobre compartilhamento e oposição à medição feita por legítimo interesse, além de revogar o consentimento. Escreva para o e-mail acima. A oposição vale para os dados do servidor; para os eventos do kit, o caminho é recusar o rastreamento e usar os canais da Meta. No site, o "Recusar" do aviso de cookies já faz a oposição, naquele navegador.

Se você comprou pelo site, preencheu o formulário antes do checkout ou tem uma conta do Focal, achamos seus dados pelo e-mail da compra, do formulário ou da conta, e você também pode apagar a conta no próprio app. Se você assinou pela App Store e não tem conta, nem o app nem o servidor de medição guardam nome ou e-mail, e por isso nem sempre conseguimos saber quais dados são seus. Para parar o rastreamento, use o ajuste do iPhone. Para os dados que estão com a Meta, você também pode usar os canais da Meta. Você também pode reclamar à ANPD.

## 12. Crianças

O Focal não é feito para menores de 13 anos. Se você acha que uma criança usou o app e quer que algo seja apagado, fale com a gente.

## 13. Mudanças

Quando esta política mudar, a data no topo muda junto.
