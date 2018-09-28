#### I have a question - who should I contact?

Please [create an issue](https://github.com/bird-team/brisbane-bird-atlas/issues/new) on the repository's issue tracker. Although you could email one of the atlas' administrators directly, creating an issue is much preferred because (i) it helps us keep track of your problem, (ii) it allows multiple people to respond, and so we might be able resolve your issue in more timely manner, (iii) it provides a public record such that if other people encounter the same issue in the future, then they can see how it was resolved. If you feel that your question is of a sensitive nature, please contact <a href="javascript:location='mailto:\u0072\u002e\u0066\u0075\u006c\u006c\u0065\u0072\u0040\u0075\u0071\u002e\u0065\u0064\u0075\u002e\u0061\u0075';void 0">Richard Fuller</a>.

#### Do I need to make a GitHub account?

If you wish to contribute to this project, you will need to [create a GitHub account](https://github.com/join?source=header-home). You do not need a GitHub account to view that atlas online or download the PDF document version of the atlas.

#### What is GitHub?

Broadly speaking, [GitHub](https://github.com) is a website for managing software projects. It provides utilities for managing different versions of software (using [Git](https://git-scm.com/)), facilitating discussions about past and proposed changes to software (using issue trackers), and integrating other online services into the software release process (such as building and serving websites from raw code).

#### What is bookdown?

From the [official bookdown website](https://bookdown.org/), "The bookdown package is an open-source [R](https://www.r-project.org/) package that facilitates writing books and long-form articles/reports with [R Markdown](https://rmarkdown.rstudio.com/)". This atlas is built using the bookdown package because (i) bookdown supports basic text formatting (e.g. italics, bold, hyperlinks, lists using the Markdown format), (ii) bookdown can produce an interactive website and PDF document version of the atlas from the same underlying plain text files (e.g. entries for the Magpie Goose in the PDF docuemnt and the interactive website can be edited by updating the [_Anseranas-semipalmata.Rmd_ file in the repository](https://github.com/bird-team/brisbane-bird-atlas/blob/master/Anseranas-semipalmata.Rmd), (iii) bookdown is designed to work seamlessly with GitHub, so that individuals can easily contribute new sections or edits to the book using an online interface, and (iv) bookdown is compatible with continuous integration services so that the entire atlas website and PDF document can be rebuilt automatically every time an individual contributes a new change to the atlas. Although contributors will not need to interact with the bookdown package itself---since contributors need only edit the R Markdown files and submit pull requests to edit the atlas---the [official bookdown book](https://bookdown.org/yihui/bookdown/) (which is also written in bookdown) provides a comprehensive introduction to bookdown.

#### What is Markdown? And what is rmarkdown?

[According to GitHub](https://guides.github.com/features/mastering-markdown/), "Markdown is a lightweight and easy-to-use syntax for styling [...] writing [...]". This means that writing in plain text documents can be styled (e.g. bolded, italicized, represented as a list, assigned a heading, etc.) using specific combinations of characters. For instance, bold text can be specified by enclosing the desired text in "\*\*" (e.g. `**insert text here**`). Standard Markdown files are typically denoted with the `.md` extension. On the other hand, [R is a statistical computing environment](https://www.r-project.org/), and [rmarkdown](https://rmarkdown.rstudio.com/) is an R package that can interpret R code inside a Markdown document and embed the results of the code inside a new Markdown document. Typically, Markdown files that contain R code---and are intended to be used with the rmarkdown package---are denoted with the `.Rmd` extension. As a consequence, all standard Markdown formatting syntax can be used in R Markdown files. For convenience, [here is a cheat sheet that outlines all the Markdown formatting commands](https://guides.github.com/pdfs/markdown-cheatsheet-online.pdf). Although contributors will not need to be overly familiar with the rmarkdown package, please refer to the [official R Markdown book](https://bookdown.org/yihui/rmarkdown/) if you would like to learn more about it.

#### What is YAML?

#### What is eBird?

#### How can I contribute to this atlas?

#### What form of English spelling should be used?

We prefer that spellings follow the Australian English (`en-AU`) dictionary.

#### Why doesn't the atlas website (or PDF document) contain my edits?

Edits---in the form of a pull request---won't be integrated into the official version of the atlas until they have been accepted by a project administrator. After the pull request has been accepted, it takes approximately 20 minutes for the PDF document to be rebuilt and approximately 60 minutes for the website to be rebuilt. You can monitor the progress of the atlas being being rebuilt by visiting the project's continuous integration services (i.e. [CircleCI for the website](https://circleci.com/gh/bird-team/brisbane-bird-atlas) and [TravisCI for the PDF document](https://travis-ci.org/bird-team/brisbane-bird-atlas)). For convenience, you can visit these web pages by clicking on their respective badges on the repository's welcome (_README.md_) page.

#### How can I update the atlas with a new version of the eBird data set?

#### How can I format the text for the PDF document version of the atlas (e.g. insert a page break)?

#### How can I add a new species to the atlas?

#### How can I change the common name for a species?

#### How can I specify (or change) which image should be used for the species' profile picture?

#### How can I add an audio track for a species?

#### How can I change the threat status for a species?

#### How can I specify if a species' map should display only land-based, marine, or both types of sampling grid cells?

#### How can I change which graphs should be displayed for a particular species?

#### How can I change which maps should be displayed for a particular species?

#### How can I change the size of the images containing the species' maps?

#### How can I change the size of the images containing species' graphs?

#### How can I change the color ramp used for the species' reporting rates in the maps?

#### How can I specify which eBird sampling protocols should be excluded from reporting rates?

#### How can I specify which eBird breeding activity codes should be used for reporting breeding?

#### How can I specify the minimum number of total checklists required for a grid cell to be considered adequately sampled for reporting rate calculations?

#### How can I specify the minimum number of total sampling events required for a grid cell to be considered adequately sampled for species' detection?

#### How can I specify (or change) the name of an atlas grid cell?

#### How can I change the names of the different vegetation classes?

#### Where is the atlas backed up?

A complete back up of the atlas can be found in a GitLab repository (https://gitlab.com/bird-team/brisbane-bird-atlas-backup). Please note that this repository is private and so cannot be viewed without authorization from an administrator.

#### What license is this project distributed under?

This atlas is licensed under [GNU General Public License (GPL version 3)](https://github.com/bird-team/brisbane-bird-atlas/blob/master/LICENSE).
