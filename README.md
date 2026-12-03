# Gerenciador de Biblioteca — projeto integrado

## Nome e matricula Grupo
Pedro Vinicius da Silva Azevedo
20250035253

Luigson Gessé de Oliveira Pereira
20250031209

Gabriel Alves Nebot
20250025963

Caio César de Carvalho Pereira Araújo
20250032206

## Logins

| Usuário | Senha | Perfil |
|---|---|---|
| `admin` | `admin123` | ADMIN (criado no 1º acesso; troque a senha na opção 7) |
| `bruna` | `senha123` | FUNCIONARIO (só com `--demo`) |
| `victor`, `arthur`, `caio`, `sophia`, `ana` | `senha123` | LEITOR (só com `--demo`) |

para rodar o --demo, basta ir em run -> edit configurations -> colocar em programs arguments --demo e Main em class, aplly e rodar, para ja ter os usuarios testes e tudo mais

## Regras de negocio idenfiticadas e nao implementadas ( D )

Suspensão automática do leitor após N atrasos, e suspensão com data de término (reativação automática).

Teto para a multa (nunca passar do valor do item).

Limite de reservas simultâneas por leitor.

Aviso ao leitor (e-mail/SMS) quando a reserva fica disponível.

Bloqueio da conta após N tentativas de login erradas;

Reserva de item cujo exemplar está em manutenção ou foi perdido (reavaliar a fila).

Consulta local de monografia (registro de uso na biblioteca, sem empréstimo).

O leitor consultar suas multas pendentes e empréstimos ativos na própria área (atualmente só pelo histórico).

Edição dos dados de um item do acervo (hoje só cadastrar, listar, buscar e remover).

Auditoria (registro de quem executou cada operação).

## Situações de risco

Situações de risco (item k): situação → problema → impacto → mitigação

1. Dois balcões emprestam o mesmo exemplar ao mesmo tempo

Situação: dois funcionários, em dois computadores ou dois terminais, usam a mesma pasta dados/ e emprestam o último exemplar de um título.
Problema: EmprestimoService.emprestar() valida as regras e só depois chama exemplar.emprestar(). Cada programa carrega os .dat na memória uma vez, ao iniciar (construtor do RepositorioArquivo), e salvar() regrava o arquivo inteiro a partir da memória. O synchronized protege só threads do mesmo programa, não dois programas. O Exemplar tem o campo versao, mas emprestar() sem argumento passa a própria versão atual, então a checagem nunca falha.
Impacto: o mesmo exemplar fica emprestado para dois leitores, ou a gravação de um balcão apaga a do outro (o último a gravar vence).
Mitigação (proposta): lock otimista. Ler a versao do exemplar no início da operação e chamar emprestar(versaoLida), recusando a segunda gravação com exceção própria. Recarregar o arquivo antes de gravar, ou travar o arquivo com FileChannel.lock.
Classes: EmprestimoService, Exemplar, RepositorioArquivo.

2. Remover item do acervo com reservas ativas

Situação: o único exemplar de um título está em manutenção, ou separado para retirada (RESERVADO), e um funcionário remove o item.
Problema: AcervoService.removerItem() só bloqueia se houver exemplar EMPRESTADO ou empréstimo aberto. As reservas PENDENTE e DISPONIVEL_RETIRADA continuam apontando para o item apagado. Depois disso, MenuLeitor.minhasReservas() chama itens.obterPorId(...) e lança EntidadeNaoEncontradaException, interrompendo a lista do leitor. A rotina de vencimentos também falha, e registra "Fila do item N" em suas falhas a cada execução.
Impacto: o leitor deixa de ver as próprias reservas, e a fila órfã nunca se resolve.
Mitigação (proposta): impedir a remoção enquanto houver reserva ativa, ou cancelar as reservas antes de remover. Tratar item inexistente em minhasReservas, como o RelatorioService já faz.
Classes: AcervoService, Reserva, MenuLeitor, VencimentoService.

3. Fila de reserva que só anda por eventos específicos

Situação: existe uma reserva PENDENTE e o exemplar volta da manutenção, ou um exemplar novo é cadastrado.
Problema: AcervoService.concluirManutencao() e adicionarExemplar() não chamam processarFila(). A fila só é processada ao reservar, cancelar, expirar, devolver ou rodar a rotina de vencimentos. Além disso, a reserva PENDENTE não tem prazo: o limiteRetirada só nasce quando o exemplar é separado. Se todos os exemplares forem perdidos, a espera é indefinida.
Impacto: o exemplar fica parado enquanto o leitor espera sem ser avisado, e o leitor pode esperar para sempre por um item que não volta.
Mitigação (proposta): disparar processarFila() nesses dois eventos e definir um prazo máximo de espera para a reserva PENDENTE.
Classes: AcervoService, ReservaService, Reserva.

4. Queda do programa no meio da gravação do arquivo

Situação: falta de energia ou fechamento forçado enquanto RepositorioArquivo.persistir() grava um .dat.
Problema: o arquivo ficaria pela metade e o sistema não conseguiria carregar os dados na próxima abertura.
Impacto: perda de leitores, empréstimos e multas.
Mitigação (implementada): a gravação é feita em arquivo temporário e depois movida de forma atômica sobre o arquivo real; ou o arquivo antigo permanece intacto, ou o novo está completo. Classe: RepositorioArquivo.

5. Administrador com senha padrão e login sem limite de tentativas

Situação: o sistema é iniciado pela primeira vez, ou entregue com a pasta dados/ já criada.
Problema: Main cria admin / admin123 e imprime isso no console. Nada obriga a trocar a senha, e AuthService.login() aceita tentativas ilimitadas.
Impacto: quem souber ou adivinhar a senha entra como ADMIN, com acesso a funcionários, remoção de leitores e perdão de multas.
Mitigação (proposta): marcar a conta inicial como senha provisória (campo em Conta) e exigir a troca no primeiro login. Bloquear a conta após N tentativas erradas, o que já consta nas regras não implementadas.
Classes: Main, AuthService, Conta.
