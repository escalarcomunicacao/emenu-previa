# eMenu — prévias independentes

Configuração: https://escalarcomunicacao.github.io/emenu-previa/

Operação: https://escalarcomunicacao.github.io/emenu-previa/eMenu-Previa4.html#login

Acesso do cliente: o garçom abre QR Code, seleciona a comanda e entrega seu link específico. O cardápio geral permite consulta sem vincular uma mesa. Minha comanda mostra somente os itens do atendimento identificado: nomes, quantidades, observações, valores, status e resumo. Não existe campo para trocar o número da comanda. Links numéricos antigos não autorizam envio; use o acesso específico gerado na prévia.

A identificação usa um token da demonstração por atendimento. No sistema definitivo, a validação deve ser feita no servidor. Esta prévia é somente uma simulação local no navegador, sem autenticação de clientes ou integração com o EDS real.

Também inclui reservas/comandas vinculadas, cancelamento e alteração de pedidos com análise da cozinha e chamados Aguardando/A caminho/Atendido.

Login de demonstração: rafael@brasa.example / demo123. Três cargos: Gerente, Garçom e Cozinheiro. Menu superior, sem menu lateral.

Publicação somente no repositório separado de prévias, na main, sem PRs. EDS real e NovoGerenciador permanecem sem alterações.
