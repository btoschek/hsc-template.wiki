This page serves as a compilation of different useful packages with related examples portraying
specific use cases. For further information and in-depth help please consult their respective
documentations.

## listings

According to the [official documentation](https://ctan.net/macros/latex/contrib/listings/listings.pdf):

> The listings package is a source code printer for LaTeX. You can typeset
> stand alone files as well as listings with an environment similar to `verbatim`
> as well as you can print code snippets using a command similar to `\verb`.
> Many parameters control the output and if your preferred programming
> language isn't already supported, you can make your own definition.

### Basic example

```latex
\begin{lstlisting}[language=Python,caption=Example snippet (Python),label=code:example_python]
import hashlib
password = '<PASSWORD>'
hashed = hashlib.md5((password + 'xBtg83').encode()).hexdigest()
print(hashed)
\end{lstlisting}
```

Document:
[[/images/listings_example_python.png|Python example]]

### Custom language definitions

If the language you're trying to typeset is not supported natively by `listings`, you need to define
a custom language definition. For basic use cases, the following example should suffice:

```latex
% Custom IL (AWL) formatting
\lstdefinelanguage{IL}{
  morekeywords={L,DTR,T,-D,/D,/R,-R,*R,SQRT,RND,ASIN},    % Custom function keywords
  sensitive=true,                                         % Only consider exact matches (technically wrong for IL)
  morecomment=[l]{//},                                    % Character sequence denoting comments
  alsoletter={-,/,*},                                     % Make "special" characters work with opcodes
  %
  basicstyle=\small\ttfamily\color{black},                % Font size used for the code
  commentstyle=\ttfamily\color{ForestGreen!30!LimeGreen}, % Comment style
  keywordstyle=\ttfamily\color{blue},                     % Keyword style
  stringstyle=\color{blue!25},                            % String literal style
  frame=single,                                           % Add a frame around the code
  showstringspaces=false,                                 % Don't underline spaces within strings only
  captionpos=b,                                           % Set caption-position to bottom
  backgroundcolor=\color{white},                          % Background color
}
```

> [!TIP]
> You can also redefine already existing languages to better fit your use case
> (for example add more keywords like custom function names).

**Example**:

Equation:
$x_3 = \frac{x_1 - x_2}{2}$

IL code:
```latex
\begin{lstlisting}[language=IL,caption=Example calculation,label=code:example_calculation]
  L     #in_x_one          // Input: x_1
  L     #in_x_two          // Input: x_2
  -D                       // x_1 - x_2
  L     2
  /D                       // (x_1 - x_2) / 2
  DTR                      // DINT to REAL
  T     #out_P_three       // Output: x_3
\end{lstlisting}
```

Document:
[[/images/listings_example_il.png|IL (AWL) example]]