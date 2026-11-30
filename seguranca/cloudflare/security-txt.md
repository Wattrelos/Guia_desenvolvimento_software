# Como configurar o Security.txt

> Para configurar o arquivo security.txt no Cloudflare, acesse a seção Segurança > Configurações no painel do seu domínio e preencha os campos exigidos pela norma RFC 9116. Esse arquivo hospeda automaticamente suas políticas de divulgação de vulnerabilidades em /.well-known/security.txt sem exigir alterações no seu servidor de origem.

## Passo a passo para acessar a ferramenta

1. Faça login no Painel de Controle do Cloudflare e selecione a sua conta e o domínio desejado.
2. No menu lateral esquerdo, acesse Segurança > Configurações.
3. Filtre as opções exibidas por Explorações de aplicativos da Web (ou localize diretamente a opção Security.txt).
4. Em Security.txt > Configurações, clique no ícone de edição (lápis) para abrir o formulário.

### Como preencher cada campo

A Documentação Oficial do Cloudflare divide os campos entre obrigatórios e opcionais.

#### Campos obrigatórios

* Contato (Contact). Informe como os pesquisadores de segurança devem reportar falhas. Você deve incluir o prefixo correto antes do endereço (exemplos: mailto:seguranca@seudominio.com.br, tel:+5511999999999 ou https://seudominio.com.br). É possível clicar em Adicionar mais para inserir múltiplos canais.
* Expira em (Expires). Defina a data e a hora em que o arquivo perderá a validade. Recomenda-se escolher um prazo de até um ano para manter as informações sempre atualizadas e válidas perante ferramentas automatizadas.

### Campos opcionais

* Criptografia (Encryption). Insira a URL de uma chave pública (como PGP) que os pesquisadores possam usar para enviar relatórios criptografados.
* Agradecimentos (Acknowledgments). Adicione o link para a página ou Hall da Fama onde sua empresa reconhece pesquisadores que ajudaram a encontrar falhas.
* Canonical. Informe o endereço completo onde o arquivo oficial está hospedado (geralmente https://seudominio.com.br) para evitar falsificações.
* Contratação (Hiring). Insira o link para a página de vagas de emprego na área de segurança da informação da sua empresa.
* Política (Policy). Adicione o link para a sua política de divulgação responsável, detalhando regras e escopo para os testes dos pesquisadores.
* Idiomas preferenciais (Preferred-Languages). Liste os códigos de idioma aceitos pela sua equipe de segurança separados por vírgula (exemplo: pt-BR, en). [1] (https://translate.google.com/translate?u=https://developers.cloudflare.com/security-center/infrastructure/security-file/&hl=pt&sl=en&tl=pt&client=sge)
Após revisar todos os campos, clique em Salvar para publicar o arquivo imediatamente na borda da rede do Cloudflare.
