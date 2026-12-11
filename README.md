# DeCifra — finanças compartilhadas para casais, famílias e grupos

> **Nome provisório.** O nome do app vai mudar; neste texto ele aparece só neste título. No resto, é "o app".

Vitrine de um projeto em desenvolvimento. O código-fonte é privado; aqui estão o problema, a arquitetura e as decisões de segurança, cada uma com o motivo.

## O problema

Quem divide a vida financeira com outra pessoa costuma usar planilha, grupo de WhatsApp e memória. Isso funciona até alguém perguntar "quanto eu te devo?" ou "quanto sobra até o fim do mês?".

O app registra as contas de cada pessoa e as compartilhadas, divide os gastos do jeito que o grupo combinar, acompanha a fatura do cartão (incluindo parcelas futuras) e organiza as cobranças entre os membros do grupo.

**O app não guarda dinheiro.** Ele registra; o pagamento acontece no banco de cada um. Essa escolha simplifica a regulação e reduz o que um atacante poderia roubar.

## Funcionalidades

- Contas pessoais e compartilhadas, com visibilidade por pessoa
- Grupos avulsos (dividir uma conta) e fixos (a casa, a família)
- Divisão flexível por lançamento (igual, por valor, por porcentagem)
- Cartão de crédito pela fatura: a compra conta no mês em que a fatura vence; a dívida inclui parcelas futuras
- Lançamentos programados e recorrentes, com projeção nos gráficos
- Cobranças entre membros do grupo
- Modo escuro, desbloqueio por biometria no celular
- Mesmo app no Android e no navegador, com uma conta só

## Arquitetura

```
 Celular (Android)        Navegador
 React Native / Expo      mesmo app, gerado para a web
          \                 /
           \   HTTPS +     /
            \  token JWT  /
          API em Python (FastAPI)
          contêiner no Google Cloud Run
                    |
          Firestore (banco do Google)
```

| Camada | Tecnologia |
|---|---|
| App | React Native com Expo (Android e web a partir do mesmo código) |
| API | Python, FastAPI, Pydantic |
| Banco | Google Cloud Firestore |
| Hospedagem | Google Cloud Run (contêiner Docker) |
| Segredos | Google Secret Manager |
| Testes | pytest, com um Firestore falso em memória |

O app nunca fala com o banco diretamente. Toda leitura e escrita passa pela API, que confere quem é o usuário e se ele pode ver aquele dado.

## Decisões de segurança

Cada item abaixo existe no código hoje.

**1. Só o servidor acessa o banco.**
O app não tem SDK nem configuração do Firebase. Por quê: não há chave de banco dentro do aplicativo para alguém extrair, e a regra de acesso fica num lugar só, no servidor, onde é testada.

**2. Servidor com o mínimo de permissão e sem arquivo de chave.**
Em produção, a API roda com uma conta de serviço própria que só pode ler e gravar no Firestore e ler um segredo. O acesso ao banco usa a identidade do serviço, sem arquivo de chave. O build usa outra conta, separada. Por quê: se o contêiner for comprometido, o estrago fica limitado, e não existe arquivo de credencial para vazar.

**3. Chave de assinatura fora do código.**
A chave que assina os tokens de login fica no Secret Manager. O servidor se recusa a iniciar na nuvem se ela faltar ou tiver menos de 32 caracteres. Por quê: com essa chave, qualquer um forjaria um login. Falhar na largada é melhor que rodar inseguro em silêncio.

**4. Senhas com bcrypt.**
Senhas são guardadas só como hash bcrypt, com tamanho mínimo. Por quê: o bcrypt é lento de propósito, e isso encarece a quebra em massa se o banco vazar.

**5. Trocar a senha derruba as sessões antigas.**
Cada token guarda a hora em que foi emitido. Se a senha mudou depois disso, o token é recusado. Por quê: a sessão no celular dura 30 dias (com biometria ao abrir). Quem troca a senha porque desconfia de algo precisa expulsar quem estiver logado.

**6. Proteção da sessão no navegador.**
No celular, o token de login fica no cofre do sistema (Keystore/Keychain) e a sessão dura 30 dias. No navegador não existe cofre equivalente, e o token fica no `localStorage`; por isso a versão web tem duas camadas a mais contra XSS. A sessão dura 12 horas: o app web se identifica no login e o servidor emite um token mais curto (falsificar esse pedido só encurtaria a própria sessão). E a página sai com uma Content-Security-Policy restrita: scripts só do próprio domínio, sem script inline e sem eval, conexões só com a própria API, e o app não pode ser embutido em outro site. Quando a sessão vence, o app apaga o token salvo e volta para a tela de login. Por quê: se algum dia entrar um script malicioso, ele tem menos como rodar e menos tempo de sessão para roubar.

**7. Recuperação de senha que não entrega informação.**
O código de 6 dígitos é gerado com fonte criptográfica e guardado só como HMAC. Vale 15 minutos, aceita poucas tentativas e tem intervalo mínimo entre envios. A resposta é a mesma exista ou não a conta, e a comparação leva o mesmo tempo para código certo ou errado. Por quê: impede descobrir quem usa o app pelo e-mail, chutar o código por força bruta e medir o tempo de resposta para adivinhá-lo.

**8. Cobranças com o mínimo de dados.**
Nas cobranças entre membros do grupo, quem recebe vê só o necessário, e cada cobrança tem validade e pode ser cancelada. Por quê: menos dado exposto é menos dado para vazar.

**9. Nada de guardar dinheiro.**
O app não tem saldo nem recebe pagamentos. Por quê: sem custódia, não há dinheiro para roubar nem dado bancário de terceiros para proteger.

**10. Autorização por grupo em cada rota.**
Toda rota exige login, e as rotas de grupo conferem se a pessoa é membro e qual é o papel dela antes de responder. Por quê: estar logado não dá direito de ver os dados dos outros.

**11. Sessão protegida contra uso por outros sites.**
O login vai no cabeçalho de cada requisição, e não em cookie. Por quê: o navegador não anexa esse token sozinho, então um site malicioso aberto no mesmo navegador não consegue agir em nome de quem está logado. O CORS ainda limita quais sites podem ler as respostas da API no navegador.

**12. Contêiner sem root e dinheiro sem ponto flutuante.**
O processo roda como usuário comum dentro do contêiner. Valores são tratados em centavos inteiros ou `Decimal`. Por quê: uma falha na aplicação não vira controle do contêiner, e R$ 0,10 + R$ 0,20 dá sempre R$ 0,30.

**13. LGPD desde o começo.**
Coleta só o necessário e mostra o mínimo para outras pessoas. Uma empresa (a controladora dos dados) é quem publica o app.

**14. Higiene do repositório.**
Varredura com gitleaks no histórico, hook de pre-commit que bloqueia segredos e alertas do Dependabot nas dependências.

## Status

Em desenvolvimento ativo. Versão beta no Android e no navegador. 101 testes automatizados passando.

<!--
## Capturas de tela

| Início | Contas | Cobranças |
|---|---|---|
| ![Início](docs/inicio.png) | ![Contas](docs/contas.png) | ![Cobranças](docs/cobrancas.png) |

Seção escondida até as imagens existirem em docs/. Usar dados fictícios: nada de nome, valor ou dado bancário real.
-->

## Autor

**Luciano Santos**: desenvolvimento full stack, segurança e LGPD.
[LinkedIn](https://linkedin.com/in/luciano-santos-66a1a0416) · [GitHub](https://github.com/lucianosantos-devsec)

---

Texto e imagens sob [CC BY-NC-ND 4.0](LICENSE). O código do app não é público.
