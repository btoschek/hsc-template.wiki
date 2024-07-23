# Customization

Generally, to not break compatibility with the base template, all discussed topics
should be integrated into a separate file called `Custom.tex` in your project's root directory.
As per convention, this file gets executed after the template has been setup and therefore can
override any setting set by the template itself. In terms of adding custom packages or settings,
it is recommended to set them here as well.

Another benefit of using this approach is the accumulation of your personal changes in a single file.
This simplifies customization drastically while also enabling you to upgrade the underlying template
to the latest version without having to worry about losing any changes you made. To get the latest
template version, just overwrite the content of your `framework` folder with the files upstream.

## Custom macros

Macros are the "bread and butter" of $\LaTeX$. Generally speaking, if there is something you need to type
repeatedly - especially long and/or intricately spelled words - you should consider creating a macro for it.
Therefore, if used correctly, you are able to change many occurrences of a word at once, without having to
find every spot in your document and replacing it manually. Especially if you are not completely sure if you
need to change something in the future, be on the safe side and create a macro for it - the time saved compared
to applying the changes manually can be substantial.

Below you can find an assorted selection of examples for handling macros in relation to this template.

### Text replacement macros

If you previously have tried setting up a "basic" text-replacement macro, you might have
ran into the following issue: either there's a space missing, or - if you include the space
into your macro - macros occuring at the end of a sentence will insert a space before the full stop.
To remedy this issue, the package `xspace` exists.

Simply include the following line into your document's preamble (e.g. `Custom.tex`):

```latex
\usepackage{xspace}
```

After that, the macro `\xspace` can be used to conditionally insert spaces where necessary.

```latex
% Simple plaintext replacement macro
\newcommand{\foss}{Free and Open Source Software\xspace}

% Assuming you have a glossary entry called "GPL",
% you can also use text-replace macros to minimize the keystrokes
% needed to type frequently recurring words.
\newcommand{\gpl}{\Gls{GPL}\xspace}
```

Finally, the macros can be used inside your document's body as is.

```latex
% Source: Wikipedia
Linux is one of the most prominent examples of \foss collaboration.
The source code may be used, modified, and distributed commercially or
non-commercially by anyone under the terms of its respective licenses,
such as the \gpl.
```

### Subsubsubsections

Adding additional subdivisions for your `\subsubsection`s can be accomplished using the following
code snippet:

```latex
% Additional layer of organisation that's not gonna appear in the toc
\newcounter{subsubsubsection}[subsubsection]
\newcommand{\subsubsubsection}[1]{\stepcounter{subsubsubsection} \textbf{#1}}
```

Afterwards, the command `\subsubsubsection` can be used analogous to sectioning macros like `\section`
or `\subsection`. 

> [!CAUTION]
> Adding additional subdivisions for sections is not officially allowed and generally discouraged
> by HS Coburg. If your work requires the use of additional subdivisions, it's recommended
> to re-evaluate your document's structure and extract segments into higher-level sections.

> [!NOTE]
> To be somewhat compatible with imposed requirements, `\subsubsubsection`s declared this way
> won't show in your Table of Contents, as well as don't have any section numbers in front of them.
> They only serve as a visual spacer between content discussing different information.

## Modifying template behaviour

As written above, you may want to change the way this template handles specific aspects of your document.
To not have your version break compatibility with upstream changes in this repository, it is advised to put
all customizations into the same `Custom.tex` file used for all your other personalizations.

### Disabling document annotations globally

When writing your document, annotating different parts of your text with additional information
can help your understanding of the underlying subject as well as provide additional points to
better explain your topic later on.

When turning in your work, you ideally want to remove any annotations in your document.
To remove all annotations without actually having to comb through the whole text, we can make
use of macro definitions again. Thus - by redefining the `\info` macro to have an empty output -
we can basically disable it from being shown in the final product.
This works for all macros defined by the template, as well as package macros.

For example:

```latex
% Remove all info annotations
\renewcommand{\info}[1]{}
```