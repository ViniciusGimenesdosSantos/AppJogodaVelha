# MauiAppJogoDaVelha

Aplicativo desenvolvido em **.NET MAUI** para a disciplina de Programação para Dispositivos Móveis II da FATEC Jahu. Implementa o clássico **Jogo da Velha (Tic-Tac-Toe)** para dois jogadores no mesmo dispositivo.

## Funcionamento do App

A tela principal exibe um tabuleiro 3x3 construído com `Grid`, onde cada célula é um `Button`. O fundo da tela utiliza um `LinearGradientBrush` (gradiente de roxo para vermelho) e os botões possuem um estilo customizado (transparentes, com borda branca e fonte grande).

A lógica do jogo funciona assim:

- Uma variável `vez` controla de quem é a jogada, alternando entre `"X"` e `"O"`.
- Ao clicar em um botão vazio, o texto do botão é preenchido com o símbolo do jogador da vez, e o botão é desabilitado para impedir novas jogadas na mesma célula.
- Após cada jogada, o app verifica todas as 8 combinações possíveis de vitória (3 linhas, 3 colunas e 2 diagonais) para "X" e para "O".
- Se alguma combinação for satisfeita, é exibido um `DisplayAlert` parabenizando o vencedor e o tabuleiro é reiniciado pelo método `Zerar()`.
- Se todas as células estiverem preenchidas sem vencedor, é exibido um alerta de empate e o tabuleiro também é reiniciado.

## Conteúdos novos aprendidos

- Uso de **Grid** com `RowDefinitions`/`ColumnDefinitions` e `Grid.Row`/`Grid.Column`/`Grid.ColumnSpan` para organizar a interface.
- Personalização visual com **LinearGradientBrush** e **GradientStop** para fundo da tela.
- Criação de **estilos reutilizáveis** (`ContentPage.Resources` + `Style TargetType="Button"`) aplicados a todos os botões.
- Identificação do elemento clicado usando `(Button)sender`, permitindo um único método de evento tratar múltiplos controles.
- Controle de estado do jogo através de variáveis de controle (`vez`) e habilitação/desabilitação dinâmica de controles (`IsEnabled`).
- Lógica condicional aplicada para verificação de vitória e empate em um jogo de tabuleiro.

## Tecnologias

- .NET 10 (MAUI)
- C# / XAML
- Plataformas suportadas: Android, iOS, MacCatalyst, Windows

## Como executar

1. Clone o repositório.
2. Abra o arquivo de solução (`.slnx`/`.sln`) no Visual Studio 2022 (ou superior) com a workload **.NET Multi-platform App UI** instalada.
3. Selecione o destino de execução (ex: Android Emulator ou Windows Machine).
4. Pressione **F5** ou clique em **Run** para compilar e executar o app.
