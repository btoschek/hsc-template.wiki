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

## TikZ / PGF

`TikZ` is probably the most powerful tool available to create graphical elements in your document.
Providing basic functionality to create generic shapes like arrows or rectangles, `TikZ` can
be used by itself or extended by other packages to streamline the user experience. A broad
assortment of code examples can be found at [texample.net](https://texample.net/tikz/examples/).

> [!NOTE]
> According to the requirements set by HS Coburg, the text inside images should match the
> document's font in style and size where possible. Using `TikZ`, this will be done automatically
> by the LaTeX compiler. This means you have to worry less about the actual requirements and can focus
> solely on your image's content and visualization.

> [!CAUTION]
> Using `TikZ` can be quite difficult and time-consuming at first. Whilst the original template author's
> opinion on the topic is that the positives outweigh the negatives, it is definitely **NOT** for everyone.
> Getting all the benefits of LaTeX (like macros, parametrization, style cohesion, ...) comes at the price
> of having to learn a more or less wide range of macros, posing a non-negligible up-front time investment
> to the writer.

### Image annotations

Using the package `tikz-imagelabels` (already included), we can highlight special points of interest in
an image. This works using **normalized image positions** to place the required TikZ nodes at specific locations,
independent of size and skew of the actual image. If you by any means need to change the image size later on,
just modify the `width` parameter of the `annotationimage` environment as everything will scale with it.

You'll find a basic example of annotating relevant parts of a cylindrical roller bearing below:

```latex
\begin{figure}[H]
  \centering
  \vspace{.4cm}
  \begin{annotationimage}{width=0.4\textwidth}{<Image name without extension>}
    \draw[annotation right = {Wälzkörper at 0.8}] to (0.65,0.75);
    \draw[annotation right = {Käfig at 0.4}] to (0.86,0.47);
    \draw[annotation left  = {Bord at 0.9}] to (0.2,0.81);
    \draw[annotation left  = {Innenring at 0.45}] to (0.56,0.5);
    \draw[annotation right = {Außenring at 0.1}] to (0.76,0.13);
    \draw[annotation right = {Laufbahn at 0.6}] to (0.72,0.52);
  \end{annotationimage}
  \caption[Aufbau eines Zylinderrollenlagers]{
    Aufbau eines Zylinderrollenlagers (geändert nach~\cite[S. 495]{Wälzlagerkatalog})
  }
  \label{fig:aufbau_crb-lager}
  \vspace{.4cm}
\end{figure}
```

> [!NOTE]
> When defining the points required for the annotations, supplying the optional parameter `grid` to the
> `annotationimage` environment will overlay the image with a normalized grid. This may speed up the
> process of defining the relevant points. (`\begin{annotationimage}[grid]{width=...`)

> [!NOTE]
> The above example uses custom captions to mask the citation from being displayed in the list of figures.
> While the text in curly braces (`{}`) will be displayed below the image, the text in angle brackets (`[]`)
> contains a stripped-down version that will be written to the list of figures.

The required citation can be found below and needs to be placed inside your `Literaturverzeichnis.bib`:

```bibtex
@book{Wälzlagerkatalog,
  title  = {Wälzlager},
  author = {{SKF Gruppe}},
  year   = {2021},
  note   = {
    digital: \url{https://cdn.skfmediahub.skf.com/api/public/094ea584acc90401/pdf_preview_medium/094ea584acc90401_pdf_preview_medium.pdf}
  },
}
```

Document:
[[/images/tikz-imagelabels_example_crb.png|Annotation of roller bearing parts (German)]]
