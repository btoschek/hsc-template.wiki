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

> [!TIP]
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

### Flow diagrams

Drawing flow diagrams with `TikZ` is comparatively simple once you get to the actual definition of
individual `node`s and their relation to each other. Below is a semi-advanced example incorporating
backgrounds, various shapes and colors, as well as rotation and transformation of individual components.

> [!NOTE]
> For the example below to work, you need to put the following into your document's preamble
> (e.g. your `Custom.tex`):
>
> ```latex
> \usetikzlibrary{
>   backgrounds,       % Enable the creation of multi-layer diagrams (used for stacking nodes)
>   fit,               % Wrap ("Fit") nodes around a group of other nodes
>   positioning        % Enable the use of `above=of <node>` syntax
> }
> ```

```latex
\begin{figure}[H]
  \centering
  \vspace{.4cm}
  \begin{tikzpicture}

    % Styles
    % NOTE: If you need these styles in multiple images, consider extracting these lines to `Custom.tex`
    \tikzstyle{arrow} = [draw, -latex, rounded corners]
    \tikzstyle{container} = [rectangle, rounded corners, minimum width=3cm, minimum height=1cm, draw]
    \tikzstyle{node} = [rectangle, rounded corners, minimum height=1cm, text centered, text width=3cm, anchor=center]

    % Nodes of the diagram, "node" in angle brackets refers to the style defined above
    \node (pos1) [node, fill=orange!25, draw=orange] at (2,0)           {Action 1};   % Explicitly place node at x = 2, y = 0
    \node (pos2) [node, fill=green!25,  draw=green,  below=1cm of pos1] {Action 2};   % Place second node 1cm below the first one
    \node (pos3) [node, fill=cyan!25,   draw=cyan,   below=2cm of pos2] {Action 3};
    \node (pos4) [node, fill=violet!25, draw=violet, right=1cm of pos3] {Action 4};
    \node (pos5) [node, fill=violet!25, draw=violet, below=1cm of pos3] {Action 5};

    % NOTE: "circle" refers to a style defined by TikZ itself
    \node (circ) [circle, fill=gray!25, draw=gray,   below=1cm of pos4, yshift=.21cm] {Circle};

    % Container that wraps a selected group of nodes
    \node (container_text) [text=gray, left = .5cm of pos2, yshift=-.6cm, rotate=90, anchor=center] {Example container};
    \begin{scope}[on background layer]
      \node (container_123) [container, fill=gray!5, draw=gray!55, fit=
        (container_text)
        (pos1)
        (pos2)
        (pos3)] {};
    \end{scope}

    % Arrows
    \draw [arrow] (pos1.south) -- (pos2.north);
    \draw [arrow] (pos2.south) -- (pos3.north);
    \draw [arrow] (pos3.east)  -- (pos4.west);
    \draw [arrow] (pos3.south) -- (pos5.north);
    \draw [arrow] (pos4.north) -- ++(up:5.5) -| (pos1.north);
    \draw [arrow] (pos5.east)  -- (circ.west);
    \draw [arrow] (pos4.south) -- (circ.north);

  \end{tikzpicture}
  \caption{Example action diagram}
  \label{fig:example_action_diagram}
  \vspace{.4cm}
\end{figure}
```

> [!TIP]
> Diagrams that contain nodes spaced in regular intervals can profit from a simpler way of declaring
> relations between each other. Even spacing between nodes can be achieved using the `\matrix` macro.
> For more information please consult the official TikZ documentation or visit
> [texample.net](https://texample.net/tikz/examples/).

Document:
[[/images/tikz_example_flow_diagram.png|Flow diagram example]]

### Circuit diagrams

Using the `circuitikz` package (already included), you can create high-grade, professional-looking electrical diagrams.
It is widely used for scientific writing all over the globe and integrates nicely with the TikZ ecosystem.

From the [official documentation](https://ctan.mc1.root.project-creative.net/graphics/pgf/contrib/circuitikz/doc/circuitikzmanual.pdf):
> The use of CircuiTikZ is, of course, not limited to academic teaching. The package gets widely
> used by engineers for typesetting electronic circuits for articles and publications all over the world.

From basic passive components like resistors and inductors to the creation of full-blown
buck-boost converter circuits, `circuitikz` has got you covered!

```latex
\begin{figure}[H]
  \vspace{.4cm}
  \centering
  \begin{circuitikz}
    \draw
      (0, 0) -- ++(right:4)
      to [short, -*] ++(up:0.5)
      -- ++(right:1)
      to [L] ++(up:2)
      to [short, -*] ++(left:1)
      -- ++(left:1)
      to [rmeterwa,t=V]
      ++(down:2)
      -- ++(right:1);
    \draw
    (0, 0)
      to [sV] ++(up:3)
      to [R] ++(right:4)
      -- ++(down:0.5);
  \end{circuitikz}
  \caption{Theoretical basis for eddy current testing}
  \label{fig:basics_ect}
  \vspace{.4cm}
\end{figure}
```

Document:
[[/images/circuitikz_example_ect.png|Circuitikz example]]
