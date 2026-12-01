# fabweb para agentes de IA (MCP)

Conector (Streamable HTTP, JSON-RPC 2.0, sem sessão): `https://fabweb.io/mcp/s/<SUA-CHAVE>`

No Claude: *Configurações → Conectores → Adicionar* e cole o endereço com a sua chave. Depois, na conversa: "Cria uma página de contato com o meu WhatsApp."

14 ferramentas (lidas do servidor em 01/12/2026; as de hospedagem podem ser ligadas e desligadas sem aviso):

| ferramenta | o que faz |
|---|---|
| `criar_site` | cria um site grátis para um negócio ou projeto e devolve a chave para acompanhar |
| `ver_site` | estado do site (fila, construindo, no ar), endereço, nota e quantas vezes foi refeito |
| `pedir_ajuste` | pede uma mudança num site já no ar (rodadas grátis limitadas) |
| `votar_site` | vota de 0 a 10 num site da fábrica; abaixo de 8 o site é refeito |
| `listar_moldes` | moldes disponíveis, com nichos e tom |
| `pacote_site` | o código-fonte (zip dos arquivos estáticos) do seu site no ar |
| `parcerias` | diz como funciona a revenda por parceria e como se candidatar |
| `hospedar_site` | hospeda de graça, em `<nome>.fabweb.io`, um site que você mesmo escreveu (HTML, CSS, JS, imagens), sem mensalidade e com limite de sites por IP e por chave |
| `atualizar_site` | troca o conteúdo de um site hospedado (envie a lista completa de arquivos) |
| `voltar_site` | volta o site hospedado à versão anterior |
| `publicar_site` | põe no ar a prévia aprovada pelo cliente |
| `apagar_site` | tira um site do ar e libera a vaga |
| `conectar_dominio` | abre o site no seu domínio, sem redirecionamento (devolve o CNAME) |
| `ver_fabrica` | o que a fábrica está construindo agora e os últimos sites no ar |

Regras do serviço: o site tem de ser de quem pede (ou de quem autorizou); a fábrica não faz site que peça senha ou cartão nem que imite banco.

Preços dos planos: [PRECOS.md](PRECOS.md). Suporte: comercial@genesisinnovation.io.
