# Política de Privacidade do Claude MCP (Google Contatos)

Vigência: 27 de dezembro de 2026

## 1. Quem responde pelos dados

Daniel Sterzeck Dian opera esta instância do app, para a própria agenda e para a agenda de
Sterzeck Imóveis Ltda.

Contato para assuntos de privacidade: <daniel@sterzeckimoveis.com.br>.

## 2. O que o app é

O app liga o assistente Claude, da Anthropic, ao Google Contatos (People API) por meio do
conector de código aberto [mcp-google-contatos](https://github.com/danielsdian/mcp-google-contatos),
hospedado em servidor administrado pelo responsável. É de uso próprio e não é oferecido ao público.

## 3. Dados acessados

Com o escopo `https://www.googleapis.com/auth/contacts`, o app lê, quando solicitado: nome,
telefones, e-mails, empresa e cargo, endereços, aniversário, observações, marcadores, campos
personalizados, sites e data da última alteração dos contatos.

## 4. Como os dados são usados

- Responder a pedidos de busca, listagem e consulta feitos pelo operador.
- Comparar a agenda com o cadastro do ERP da imobiliária.
- Criar um contato, ou alterar nome, telefones e e-mails, acrescentar uma observação ou um
  marcador existente.

Toda gravação tem duas etapas: o app mostra a prévia e só grava após a confirmação do operador.
O app não tem função de excluir contatos.

## 5. Compartilhamento

- **Anthropic (Claude):** os dados devolvidos pelo app são enviados ao assistente para atender
  ao pedido do operador e podem ficar no histórico da conversa. A Anthropic pode processá-los
  fora do Brasil, conforme os [termos e políticas dela](https://www.anthropic.com/legal).
- **Infraestrutura:** provedores de hospedagem e rede do servidor processam o tráfego.
- **Exigência legal:** quando a lei ou uma ordem de autoridade competente obrigar.

Os dados não são vendidos, não são usados para publicidade nem para análise de crédito, e não
são usados para desenvolver, melhorar ou treinar modelos de inteligência artificial
generalizados.

## 6. Armazenamento e proteção

- O conector não mantém banco de dados nem cópia da agenda. Cada consulta lê o Google Contatos
  e descarta os dados após responder.
- O token de acesso fica só em memória. As credenciais de longo prazo ficam em arquivo de
  ambiente no servidor.
- CPF, CNPJ e dados bancários identificados são mascarados antes de chegar ao assistente.
  Telefones, e-mails, endereços e observações não são mascarados, pois são o objeto do app.
- As gravações geram registro de auditoria com o identificador do contato, os nomes dos campos
  alterados e um hash, sem os valores.
- Registros técnicos do servidor (rota, data, resultado e, no proxy, endereço IP) servem à
  segurança e ao diagnóstico.

## 7. Retenção e exclusão

A agenda continua no Google e é controlada pelo dono da conta. Os registros técnicos e de
auditoria são guardados enquanto necessários para segurança e diagnóstico. O histórico das
conversas segue as regras da conta Claude do operador, que pode apagá-las.

## 8. Como revogar o acesso

O dono da conta Google pode remover o acesso do app a qualquer momento na própria Conta Google,
na área de conexões com apps de terceiros, e pode pedir a exclusão das credenciais e dos
registros pelo contato acima.

## 9. Direitos dos titulares (LGPD)

Quem tem dados na agenda pode pedir confirmação do tratamento, acesso, correção, anonimização ou
exclusão, informação sobre compartilhamento e os demais direitos do art. 18 da Lei 13.709/2018,
pelo contato acima. O tratamento se apoia na execução de contratos e no legítimo interesse na
gestão dos próprios contatos.

## 10. Uso de dados das APIs do Google

O uso e a transferência das informações recebidas das APIs do Google seguem a
[Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy),
inclusive os requisitos de uso limitado (Limited Use).

*The use and transfer to any other app of information received from Google APIs will adhere to
the Google API Services User Data Policy, including the Limited Use requirements.*

## 11. Alterações

Mudanças nesta política são publicadas nesta página, com nova data de vigência.
