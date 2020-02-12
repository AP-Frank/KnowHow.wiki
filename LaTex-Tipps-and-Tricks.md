# Header and Footer

Define custom headers and footers:

````tex
% used packages
\usepackage{lastpage}
\usepackage{fancyhdr}

\pagestyle{fancy}
\fancyhf{}
\fancyhead[C]{Erscheint als Kopfzeile auf jeder standard Seite}
\rfoot{Page \thepage \hspace{1pt} of \pageref{LastPage}} % footer which displays the current page number

% define a special style for special pages
\fancypagestyle{myspecialstyle}
{
	\fancyhf{}
	\renewcommand{\headrulewidth}{0pt}
	\fancyhead[C]{Special HEADER text}
	\fancyfoot[C]{Special FOOTER text}
}


% use the following line in every page which should adhere to this special style
% \thispagestyle{myspecialstyle}
````

# Output from scripts in LaTex
Use the following commads to pipe the output of the command (within ") directly into the created file.

````tex
\immediate\input{|"git describe --tags --long"}
````

**Note:** Set --shell-escape flag for the pdflatex compiler