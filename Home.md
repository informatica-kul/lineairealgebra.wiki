Welcome to the lineairealgebra wiki!

# LaTeX installatie: 
Volg de handleiding van ULYSSIS om LaTeX op je computer te installeren: ftp://ftp.ulyssis.org/workshops/LaTeX/instructions.pdf

De installers kan je hieronder vinden:

### Windows
Installeer [TeX Live](ftp://ftp.ulyssis.org/workshops/LaTeX/installers/TeXLive.zip)
### Mac OS X
Installeer [MacTex](ftp://ftp.ulyssis.org/workshops/LaTeX/installers/MacTeX.pkg)

Linux: installeer TeX Live via je package manager
* Fedora: https://docs.fedoraproject.org/en-US/neurofedora/latex/
  * `sudo dnf install texlive-scheme-basic` Veel zaken ga je manueel moeten installeren
  * `sudo dnf install texlive-scheme-medium` Mogelijk ga je sommige dingen manueel moeten installeren
  * `sudo dnf install texlive-scheme-full`
* Ubuntu: 
  * `sudo apt install texlive-latex-recommended` mogelijk ga je enkele dingen missen en dus manueel moeten installeren
  * `sudo apt install texlive-full` als je genoeg ruimte hebt


***

# Help ik krijg een error
### ``File `tikz.sty' not found. \usepackage``

Je mist een bepaalde package. Op Windows of Mac OS X gaat er iets foutgelopen zijn bij de installatie.
Op Linux kan je die gemakkelijk installeren:

* Fedora: `sudo dnf install 'tex(tikz.sty)'`
* Ubuntu:
  * Zoek het pakket: `apt-file -x search '/tikz.sty$'`
  * Kies uit de resultaten het juiste pakket en installeer het: `sudo apt install texlive-pictures`

