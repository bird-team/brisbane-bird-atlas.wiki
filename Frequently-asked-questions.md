#### I have a question - who should I contact?

Please [create an issue](https://github.com/bird-team/brisbane-bird-atlas/issues/new) on the repository's issue tracker. Although you could email one of the atlas administrators directly, creating an issue is much preferred because (i) it helps us keep track of your problem, (ii) it allows multiple people to respond, and so we might be able resolve your issue in more timely manner, (iii) it provides a public record such that if other people encounter the same issue in the future, then they can see how it was resolved. If you feel that your question is of a sensitive nature, please contact <a href="javascript:location='mailto:\u0072\u002e\u0066\u0075\u006c\u006c\u0065\u0072\u0040\u0075\u0071\u002e\u0065\u0064\u0075\u002e\u0061\u0075';void 0">Richard Fuller</a>.

#### What is GitHub?

Broadly speaking, [GitHub](https://github.com) is a website for managing software projects. It provides utilities for managing different versions of software (using [Git](https://git-scm.com/)), facilitating discussions about past and proposed changes to software (using issue trackers), and integrating other online services into the software release process (such as building and serving websites from raw code).

#### Do I need to make a GitHub account?

If you wish to contribute to this project, you will need to [create a GitHub account](https://github.com/join?source=header-home). You do not need a GitHub account to view that atlas online or download the PDF document version of the atlas.

#### What is bookdown?

From the [official bookdown website](https://bookdown.org/), "The bookdown package is an open-source [R](https://www.r-project.org/) package that facilitates writing books and long-form articles/reports with [R Markdown](https://rmarkdown.rstudio.com/)". This atlas is built using the bookdown package because (i) bookdown supports basic text formatting (e.g. italics, bold, hyperlinks, lists using the Markdown format), (ii) bookdown can produce an interactive website and PDF document version of the atlas from the same underlying plain text files (e.g. entries for the Magpie Goose in the PDF document and the interactive website can be edited by updating the [_Anseranas-semipalmata.Rmd_ file in the repository](https://github.com/bird-team/brisbane-bird-atlas/blob/master/Anseranas-semipalmata.Rmd), (iii) bookdown is designed to work seamlessly with GitHub, so that individuals can easily contribute new sections or edits to the book using an online interface, and (iv) bookdown is compatible with continuous integration services so that the entire atlas website and PDF document can be rebuilt automatically every time an individual contributes a new change to the atlas. Although contributors will not need to interact with the bookdown package itself---since contributors need only edit the R Markdown files and submit pull requests to edit the atlas---the [official bookdown book](https://bookdown.org/yihui/bookdown/) (which is also written in bookdown) provides a comprehensive introduction to bookdown.

#### What is Markdown? And what is rmarkdown?

[According to GitHub](https://guides.github.com/features/mastering-markdown/), "Markdown is a lightweight and easy-to-use syntax for styling [...] writing [...]". This means that writing in plain text documents can be styled (e.g. bolded, italicized, represented as a list, assigned a heading, etc.) using specific combinations of characters. For instance, bold text can be specified by enclosing the desired text in "\*\*" (e.g. `**insert text here**`). Standard Markdown files are typically denoted with the `.md` extension. On the other hand, [R is a statistical computing environment](https://www.r-project.org/), and [rmarkdown](https://rmarkdown.rstudio.com/) is an R package that can interpret R code inside a Markdown document and embed the results of the code inside a new Markdown document. Typically, Markdown files that contain R code---and are intended to be used with the rmarkdown package---are denoted with the `.Rmd` extension. As a consequence, all standard Markdown formatting syntax can be used in R Markdown files. For convenience, [here is a cheat sheet that outlines all the Markdown formatting commands](https://guides.github.com/pdfs/markdown-cheatsheet-online.pdf). Although contributors do not need to be overly familiar with using the rmarkdown package, please refer to the [official R Markdown book](https://bookdown.org/yihui/rmarkdown/) if you would like to learn more about it.

#### What is YAML?

[YAML](http://yaml.org/)(YAML Ain't Markup Language) is a human-readable language for encoding data. In other words, YAML is a format for specifying data and parameters that both humans and computers can understand. Conventionally, YAML files are given the `.yml` extension. Since the atlas is written using [bookdown](https://bookdown.org/), many of the parameters that determine how the atlas website and PDF document should be built are encoded in YAML (e.g. [_\_output.yml_](https://github.com/bird-team/brisbane-bird-atlas/blob/master/_output.yml) and [_bookdown.yml_](https://github.com/bird-team/brisbane-bird-atlas/blob/master/_bookdown.yml)). Additionally, parameters for customizing the appearance and calculations that underpin the species' graphs, maps, tables are also encoded in YAML (i.e. [_data/parameters/parameters.yml_](https://github.com/bird-team/brisbane-bird-atlas/blob/master/data/parameters/parameters.yaml)). In general, only atlas administrators should modify the atlas' YAML configuration files because this can have serious impacts on the accuracy of the atlas and, in some cases, cause the automated deployment services to fail. If you have a suggestion for modifying a particular parameter in a YAML file, please [post an issue providing the rationale for discussion with the atlas administrators](https://github.com/bird-team/brisbane-bird-atlas/issues/new).

#### What is eBird?

[According to Wikipedia](https://en.wikipedia.org/wiki/EBird), "[eBird](https://ebird.org/explore) is an online database of bird observations providing scientists, researchers and amateur naturalists with real-time data about bird distribution and abundance." This database is hosted by the The [Cornell Lab of Ornithology](http://www.birds.cornell.edu) and can be downloaded from the [official eBird website](https://ebird.org/science/download-ebird-data-products). This project uses data downloaded for the Brisbane region.

#### How can I contribute to this atlas?

You can contribute to the atlas by (i) identifying a page or section to which you would like to contribute, (ii) navigating to that section in the online version of the atlas, (iii) clicking the edit icon on the website's menu bar (![Edit Button](edit-btn.png)), (iv) editing plain text file, and (v) [submitting a pull request](https://help.github.com/articles/about-pull-requests/) (i.e. a request to merge your changes into the main version of the atlas). You will need a GitHub account to do this. If you wish make large changes or edits to the text, then [post an issue on the repository's issue tracker](https://github.com/bird-team/brisbane-bird-atlas/issues/new) to discuss it with the atlas administrators. When making large changes to a page or section, you might find it useful to first draft the edits in a separate program (e.g. Notepad) so that you can save the file to your computer and resume editing at a later date (e.g. in case your web browser crashes or you need to shut off your computer).

#### What form of English spelling should be used?

We prefer that spellings follow the Australian English (`en-AU`) dictionary.

#### Why doesn't the atlas website (or PDF document) contain my edits?

Edits---in the form of a pull request---won't be integrated into the official version of the atlas until they have been accepted by a project administrator. After the pull request has been accepted, it takes approximately 20 minutes for the PDF document to be rebuilt and approximately 90 minutes for the website to be rebuilt. You can monitor the progress of the atlas being being rebuilt by visiting the project's continuous integration services (i.e. [CircleCI for the website](https://circleci.com/gh/bird-team/brisbane-bird-atlas) and [TravisCI for the PDF document](https://travis-ci.org/bird-team/brisbane-bird-atlas)). For convenience, you can visit these web pages by clicking on their respective badges on the repository's welcome (_README.md_) page.

#### How can I format the text for the PDF document version of the atlas (e.g. insert a page break)?

The atlas provides various commands for advanced text formatting. Please consult the [Content and formatting commands guide](https://github.com/bird-team/brisbane-bird-atlas/wiki/Content-and-formatting-commands).

#### How can I add a new species to the atlas?

Please note that atlas administrators are generally responsible for this task. If you are not an administrator and believe that a new species should be added to the atlas, please [post an issue on the repository's issue tracker](https://github.com/bird-team/brisbane-bird-atlas/issues/new). To add a new species, please follow these instructions:
1. Clone the repository to your computer.
2. Open the _data/species/atlas_list.xlsx_ file.
3. Create a new row for the species and fill in all the columns following conventions (see other FAQs for information on this). Please ensure that the species' scientific name matches that in the eBird record data. When finished, save and close the spreadsheet. To obtain the species_order, refer to the current version of the eBird taxonomy.
4. Create a new R Markdown file for the new species in the top-level of repository where the other R Markdown files are located. This file should follow the same conventions as the other files (i.e. species' scientific name separated by hyphens). When finished, save and close the R Markdown file.
5. Open the _\_bookdown.yml_ file. Insert the file name on a new line, prefixed by a hyphen, based on where the new species' page should appear in the book. When finished, save and close the text file.
6. Now you will need to [make all the atlas graphs, maps, tables, and widgets and push them to the atlas' online storage](https://github.com/bird-team/brisbane-bird-atlas/wiki/Frequently-asked-questions#how-can-i-remake-all-of-the-the-species-graphs-maps-tables-and-interactive-widgets-and-the-surveyor-sheets-too).
7. Finally, you can commit the new version of the spreadsheet to the repository and push it to the master branch to begin rebuilding the atlas website and PDF document.

#### How can I change the common name for a species?

Please note that atlas administrators are generally responsible for this task. If you are not an administrator and believe that a species has been assigned an incorrect common name, please [post an issue on the repository's issue tracker](https://github.com/bird-team/brisbane-bird-atlas/issues/new). To change the common name for a particular species, please follow these instructions:
1. Clone the repository to your computer.
2. Open the _data/species/atlas_list.xlsx_ file.
3. Find the row that corresponds to the species which needs updating.
4. Change the data in the "species_preferred_English_name" as desired.
5. Save and close the spreadsheet.
6. Finally, you can commit the new version of the spreadsheet to the repository and push it to the master branch to begin rebuilding the atlas website and PDF document using the new common names.

Note that if you are changing the binomial (scientific) name for a species, there are many more fields that need to be modified, as many aspects of the atlas rely on consistent naming of species. Please do not attempt to do this without discussing with an atlas administrator first.

#### How can I specify (or change) which image should be used for the species' profile picture?

Please note that atlas administrators are generally responsible for this task. If you are not an administrator and wish to propose a new profile picture for a species, please [post an issue on the repository's issue tracker](https://github.com/bird-team/brisbane-bird-atlas/issues/new). To specify an image for a species' profile picture, please follow these instructions:
1. The image must be sized in a 16:9 aspect ratio so that it fits correctly in the web and PDF versions of the Atlas.
2. To make sure that the new profile image remains available in the future, upload it to the atlas' [Flickr account](https://www.flickr.com/photos/159495711@N04/).
3. Now find the URL for the image. To achieve this, (i) click on the "You" button in the menu for a list of all the photos, (ii) scroll down to find the photo that you just uploaded, (iii) click on the desired photo, (iv) click on the download button (![Download button](download-btn.png)), (iv) right click on the desired image size, and (v) select "Copy link address". For more information, see [Flickr's official help page on finding the URL for images](https://help.flickr.com/en_us/get-the-url-of-a-flickr-photo-S1Hnnmjym).
4. Clone the repository to your computer.
5. Open the _data/species/atlas_list.xlsx_ file.
6. Find the row that corresponds to the species which needs updating.
7. Copy the image URL into the "profile_url" column.
8. Save and close the spreadsheet.
9. Finally, you can commit the new version of the spreadsheet to the repository and push it to the master branch to begin rebuilding the atlas website and PDF document using the new photo.

#### How can I add an audio track for a species?

Please note that atlas administrators are generally responsible for this task. If you are not an administrator and wish to propose an audio track for a species, please [post an issue on the repository's issue tracker](https://github.com/bird-team/brisbane-bird-atlas/issues/new). To specify or add a new audio track for a species, please follow these instructions:
1. Find the web address (URL) for the desired audio track.
2. Clone the repository to your computer.
3. Open the _data/audio/audio.xlsx_ spreadsheet file.
4. Find the row that corresponds to the species which needs updating. If the species is not present in this file, then add create a new row using its scientific name as it appears in the _data/species/atlas_list_ spreadsheet file.
5. Fill in the details for the new audio track.
6. Save and close the spreadsheet.
7. Finally, you can commit the new version of the spreadsheet to the repository and push it to the master branch to begin rebuilding the atlas website using the audio track.

#### How can I remake all of the the species' graphs, maps, tables, and interactive widgets, and the surveyor sheets too?

Please note that atlas administrators are generally responsible for this task. If you are not an administrator and observed that all or some of the species' graphs, maps, tables, and interactive widgets need to be remade, please [post an issue on the repository's issue tracker](https://github.com/bird-team/brisbane-bird-atlas/issues/new). To complete this task, please follow these instructions:

0. You will need Docker Desktop installed and running, as well as CygWin and the latest version of Rtools. Make sure Docker Desktop is allocated a sufficiently high CPU core count and RAM threshold, as this may cause errors down the line if it does not have sufficient resources.
1. You will require a copy of the _.Renviron_ file that contains secret passwords for interacting with the `brisbane-bird-atlas` GitHub repository and Google Maps. This file should be located in your HOME directory (e.g. `C:\\Users\\$USER\\Documents` or `/home/$USER`). If you do not have a copy of this file, please contact the other atlas administrators. This .Renviron file also needs a valid GOOGLE_TOKEN string - see [issue 119](https://github.com/bird-team/brisbane-bird-atlas/issues/119) for instructions.
2. Clone the repository to your computer.
3. Open the command prompt (or terminal) and navigate to the directory where you have cloned the repository.
4. Download a copy of the build environment using the command `make pull_image`.
5. If you only wish to update the graphs, maps, tables, interactive widgets and/or surveyor sheets for a subset of the data (e.g. certain species or grid cells), you may wish to execute the command `make pull_assets` now. This will fetch the latest version of the assets from the [atlas' online storage](https://github.com/bird-team/brisbane-bird-atlas/releases/tag/v.0.0.1), and so it will skip remaking certain assets if it detects that the parameters and data previously used to create the assets have not changed. If you wish to make all of the assets from scratch, then do not execute this command.
6. Execute the command `make assets` to remake all the species' graphs, maps, tables, interactive widgets, and surveyor sheets. Note that you may encounter errors if species' have updated the eBird records, parameters, species' metadata (in the _data/species/atlas_list.xlsx_ spreadsheet file), or grid metadata (in the _data/grid/grid-metadata.xlsx_ spreadsheet file). If you encountered errors, you will need to rerun the command until no errors are output. **Note that this process can take several days to execute on a standard desktop computer.** You can speed this up by modifying the `threads` parameter in the _data/parameters/parameters.yml_ configuration file.
7. Now that you have created all the graphs, maps, tables, widgets, and surveyor sheets for the atlas using the new version of the database---which should be present in the _assets/graphs_, _assets/tables_, _assets/tables_, _assets/widgets_, _assets/surveyor-sheets_ directories---you need to push them to the online storage location so that they can be used when building newer versions of the atlas. To achieve this, execute the command `make push_assets`. **Please note that executing this command is dangerous because it will overwrite the previous version of maps, graphs, tables, widgets, and surveyor sheets used by the atlas.**.
8. After pushing the assets to the [atlas' online storage](https://github.com/bird-team/brisbane-bird-atlas/releases/tag/v.0.0.1), they will be available for future versions of atlas website and PDF document.

#### How can I change the threat status for a species?

Please note that atlas administrators are generally responsible for this task. If you are not an administrator and detect an error in the threat list status for one or more species, please [post an issue on the repository's issue tracker](https://github.com/bird-team/brisbane-bird-atlas/issues/new). To change the threat status for a particular species, please follow these instructions:
1. Clone the repository to your computer.
2. Open the _data/species/atlas_list.xlsx_ file.
3. Find the row that corresponds to the species which needs updating.
4. Change the data in the "iucn_threat_status", "national_threat_status", or "qld_threat_status" column as needed (these correspond to the species' IUCN Red List status, national threat status, and Queensland status respectively).
5. Save and close the spreadsheet.
6. Now you will need to [remake the atlas' tables and push them to the atlas' online storage](https://github.com/bird-team/brisbane-bird-atlas/wiki/Frequently-asked-questions#how-can-i-remake-all-of-the-the-species-graphs-maps-tables-and-interactive-widgets-and-the-surveyor-sheets-too).
7. Finally, you can commit the new version of the spreadsheet to the repository and push it to the master branch to begin rebuilding the atlas website and PDF document using tables.

#### How can I specify if a species' map should display only land-based, marine, or both types of sampling grid cells?

Please note that atlas administrators are generally responsible for this task. If you are not an administrator and believe that the grid cells depicted for a particular species are not representative of its known habitat use, please [post an issue on the repository's issue tracker](https://github.com/bird-team/brisbane-bird-atlas/issues/new). To change which grid cells a species' map should display, please follow these instructions:
1. Clone the repository to your computer.
2. Open the _data/species/atlas_list.xlsx_ file.
3. Find the row that corresponds to the species which needs updating.
4. Change the data in the "distribution" column to one of `land`, `marine` or `both`.
5. Save and close the spreadsheet.
6. Now you will need to [remake the atlas' graphs, maps, tables, and widgets and push them to the atlas' online storage](https://github.com/bird-team/brisbane-bird-atlas/wiki/Frequently-asked-questions#how-can-i-remake-all-of-the-the-species-graphs-maps-tables-and-interactive-widgets-and-the-surveyor-sheets-too).
7. Finally, you can commit the new version of the spreadsheet to the repository and push it to the master branch to begin rebuilding the atlas website and PDF document using the new graphs, maps, tables, and interactive widgets.

#### How can I change which graphs should be displayed for a particular species?

Please note that atlas administrators are generally responsible for this task. If you are not an administrator and feel that that a particular species' is missing an important graph, please [post an issue on the repository's issue tracker](https://github.com/bird-team/brisbane-bird-atlas/issues/new). To change which graphs should be displayed for a particular species, please follow these instructions:
1. Clone the repository to your computer.
2. Open the _data/species/atlas_list.xlsx_ file.
3. Find the row that corresponds to the species which needs updating.
4. Decide which graphs should be displayed. The following codes are used to represent the graphs: (`1`) reporting rate by vegetation, (`2`) elevation by month, (`3`) reporting rate by month, (`4`) count of records by month, (`5`) breeding activity by month, and (`6`) reporting rate by year.
5. Enter the codes for the desired graph into the "graphs" column, in order of preference and delimited by underscores. For instance, if the elevation by month graph is required, then enter the value `2` into the cell. If the reporting rate by year and reporting rate by month graphs are required, enter the value `6_3` into the cell.
6. Save and close the spreadsheet.
7. Now you will need to [remake the atlas' graphs and push them to the atlas' online storage](https://github.com/bird-team/brisbane-bird-atlas/wiki/Frequently-asked-questions#how-can-i-remake-all-of-the-the-species-graphs-maps-tables-and-interactive-widgets-and-the-surveyor-sheets-too).
8. Finally, you can commit the new version of the spreadsheet to the repository and push it to the master branch to begin rebuilding the atlas website and PDF document using new graphs.

#### How can I change which maps should be displayed for a particular species?

Please note that atlas administrators are generally responsible for this task. If you are not an administrator and feel that a particular species is missing an important map, please [post an issue on the repository's issue tracker](https://github.com/bird-team/brisbane-bird-atlas/issues/new). To change which maps should be displayed for a particular species, please follow these instructions:
1. Clone the repository to your computer.
2. Open the _data/species/atlas_list.xlsx_ file.
3. Find the row that corresponds to the species which needs updating.
4. Decide which maps should be displayed. The following codes are used to represent the maps: (`1`) reporting rates across the entire year, (`2`) reporting rates in summer, (`3`) reporting rates in autumn, (`4`) reporting rates in winter, (`5`) reporting rates in spring, and (`6`) detection.
5. Enter the codes for the desired maps into the "maps" column, in order of preference and delimited by underscores. For instance, if just the reporting rate across the entire year is required, then enter the value `1` into the cell. If the reporting rate in autumn and winter are desired, then enter the value `3_4` into the cell.
6. Save and close the spreadsheet.
7. Now you will need to [remake the atlas' maps and interactive widgets and push them to the atlas' online storage](https://github.com/bird-team/brisbane-bird-atlas/wiki/Frequently-asked-questions#how-can-i-remake-all-of-the-the-species-graphs-maps-tables-and-interactive-widgets-and-the-surveyor-sheets-too).
8. Finally, you can commit the new version of the spreadsheet to the repository and push it to the master branch to begin rebuilding the atlas website and PDF document using the new maps and widgets.

#### How can I specify (or not) if a species should appear in the surveyor sheet checklists?

Please note that atlas administrators are generally responsible for this task. If you are not an administrator and feel that a particular species should be omitted or present in the surveyor sheet checklists, please [post an issue on the repository's issue tracker](https://github.com/bird-team/brisbane-bird-atlas/issues/new). To change which species appear in the surveyor sheet checklists, please follow these instructions:
1. Clone the repository to your computer.
2. Open the _data/species/atlas_list.xlsx_ file.
3. Find the row that corresponds to the species which needs updating.
4. Scroll right-wards to the "surveyor_sheet_checklist" column. Species that are associated with a value `TRUE` will appear in the checklists and species that are associated with a value `FALSE` will not. Please change the value in the cell as desired.
5. Save and close the spreadsheet.
6. Now you will need to [remake the atlas' surveyor sheets and push them to the atlas' online storage](https://github.com/bird-team/brisbane-bird-atlas/wiki/Frequently-asked-questions#how-can-i-remake-all-of-the-the-species-graphs-maps-tables-and-interactive-widgets-and-the-surveyor-sheets-too).
7. Finally, you can commit the new version of the spreadsheet to the repository and push it to the master branch to begin rebuilding the atlas website and PDF document using the new maps and widgets.

#### How can I add an external resource badge (logo/link) for a species?

Please note that atlas administrators are generally responsible for this task. If you are not an administrator and wish to propose an audio track for a species, please [post an issue on the repository's issue tracker](https://github.com/bird-team/brisbane-bird-atlas/issues/new). To specify or add a new audio track for a species, please follow these instructions:
1. Clone the repository to your computer.
2. Identify which external resource you want to update (e.g. eBird).
3. Identify the web address (URL) to which the badge should link (e.g. the species' account on eBird).
4. Identify the column name that contains the links for the desired external resource (e.g. `ebird_link`). You can find these column names listed under the `external_resource_column_names` parameter in _data/parameters/parameters.yaml_ file.
5. Open the _data/species/atlas_list.xlsx_ file.
6. Find the row that corresponds to the species which needs updating.
7. Scroll right-wards to the column containing the links for the external resource (per step 4). Please change the value in the cell to the desired web address.
8. Save and close the spreadsheet.
9. Finally, you can commit the new version of the spreadsheet to the repository and push it to the master branch to begin rebuilding the atlas website and PDF document.

#### How can I change the logo that appears in a badge?

Please note that atlas administrators are generally responsible for this task. If you are not an administrator and wish to propose an audio track for a species, please [post an issue on the repository's issue tracker](https://github.com/bird-team/brisbane-bird-atlas/issues/new). To specify or add a new audio track for a species, please follow these instructions:
1. Clone the repository to your computer.
2. Copy the new logo image into the _data/logos_ folder.
3. Open the _data/parameters/parameters.yaml_ file in Notepad.
4. Change the parameter under `logos` and `external_resources` to the file path for the new image logo. Note that these paths must be relative (e.g. _data/logos/ala_small.svg_).
5. Save and close the _data/parameters/parameters.yaml_ file.
6. Open the command prompt, navigate to the directory containing atlas, execute the command `make badges`, and then close the command prompt.
7. The corresponding badge should now be updated in the _assets/badges_ folder. You can check this by opening the file.
9. Finally, you can commit the new version of the badge to the repository and push it to the master branch to begin rebuilding the atlas website with the new badge.

#### How can I change the size of the images containing the species' maps?

Please note that atlas administrators are generally responsible for this task. If you are not an administrator and believe the the sizes of the species' maps are inappropriate, please [post an issue on the repository's issue tracker](https://github.com/bird-team/brisbane-bird-atlas/issues/new). To change the size of the images containing the species' maps, please follow these instructions:
1. Clone the repository to your computer.
2. Open YAML _data/parameters/parameters.yml_ configuration file in Notepad (or similar plain text editing program).
3. The `maps` field contains parameters that correspond to the species' maps. Here, you can specify the height and width (in inches) of images based on the number of panels that they contain. Now, change the numbers as desired.
4. Save and close the YAML _data/parameters/parameters.yml_ configuration file.
5. Now you will need to [remake the atlas' maps and push them to the atlas' online storage](https://github.com/bird-team/brisbane-bird-atlas/wiki/Frequently-asked-questions#how-can-i-remake-all-of-the-the-species-graphs-maps-tables-and-interactive-widgets-and-the-surveyor-sheets-too).
6. Finally, you can commit the new version of the spreadsheet to the repository and push it to the master branch to begin rebuilding the atlas PDF document using the new maps.

#### How can I change the size of the images containing species' graphs?

Please note that atlas administrators are generally responsible for this task. If you are not an administrator and believe the the sizes of the species' graphs are inappropriate, please [post an issue on the repository's issue tracker](https://github.com/bird-team/brisbane-bird-atlas/issues/new). To change the size of the images containing the species' graphs, please follow these instructions:
1. Clone the repository to your computer.
2. Open YAML _data/parameters/parameters.yml_ configuration file in Notepad (or similar plain text editing program).
3. The `graphs` field contains parameters that correspond to the species' maps. Here, you can specify the height and width (in inches) of images based on the number of panels that they contain. Now, change the numbers as desired.
4. Save and close the YAML _data/parameters/parameters.yml_ configuration file.
5. Now you will need to [remake the atlas' graphs and push them to the atlas' online storage](https://github.com/bird-team/brisbane-bird-atlas/wiki/Frequently-asked-questions#how-can-i-remake-all-of-the-the-species-graphs-maps-tables-and-interactive-widgets-and-the-surveyor-sheets-too).
6. Finally, you can commit the new version of the spreadsheet to the repository and push it to the master branch to begin rebuilding the atlas PDF document using the new maps.

#### How can I change the color ramp used for the species' reporting rates in the maps?

Please note that atlas administrators are generally responsible for this task. If you are not an administrator and would like to suggest a new color palette for depicting species' reporting rates, please [post an issue on the repository's issue tracker](https://github.com/bird-team/brisbane-bird-atlas/issues/new). To update the color ramps used for depicting species' reporting rates, please follow these instructions:
1. Clone the repository to your computer.
2. Open YAML _data/parameters/parameters.yml_ configuration file in Notepad (or similar plain text editing program).
3. The `maps` field contains parameters that correspond to the species' maps, and the subfield `colours` contains color codes for generating the color ramp  in [hex format](https://en.wikipedia.org/wiki/Web_colors). Here, you can specify the desired colors for the color ramp in order from the color that should be assigned to the lowest reporting rate to the color that should be assigned to the greatest reporting rate. Now, change the color codes as desired.
4. Save and close the YAML _data/parameters/parameters.yml_ configuration file.
5. Now you will need to [remake the atlas' maps and interactive widgets and push them to the atlas' online storage](https://github.com/bird-team/brisbane-bird-atlas/wiki/Frequently-asked-questions#how-can-i-remake-all-of-the-the-species-graphs-maps-tables-and-interactive-widgets-and-the-surveyor-sheets-too).
6. Finally, you can commit the new version of the spreadsheet to the repository and push it to the master branch to begin rebuilding the atlas website and PDF document using the new maps and interactive widgets.

#### How can I specify which eBird sampling protocols should be excluded from reporting rates?

Please note that atlas administrators are generally responsible for this task. If you are not an administrator and detect an error in which eBird sampling protocols should be excluded from reporting rates, please [post an issue on the repository's issue tracker](https://github.com/bird-team/brisbane-bird-atlas/issues/new). To specify which localities should be excluded, please follow these instructions:
1. Clone the repository to your computer.
2. Open YAML _data/parameters/parameters.yml_ configuration file in Notepad (or similar plain text editing program).
3. The `records` field contains parameters that correspond to the species' eBird records, and the subfield `omit_protocol_names` contains codes for sampling events that should be excluded from reporting rate calculations (e.g. `Incidental`). Now, change the protocols as desired. If multiple protocols should be excluded, be sure to use the YAML format for specifying multiple values (e.g. see the `breeding_activity_names` subfield for example).
4. Save and close the YAML _data/parameters/parameters.yml_ configuration file.
5. Now you will need to [remake the atlas' graphs, maps, tables, and interactive widgets and push them to the atlas' online storage](https://github.com/bird-team/brisbane-bird-atlas/wiki/Frequently-asked-questions#how-can-i-remake-all-of-the-the-species-graphs-maps-tables-and-interactive-widgets-and-the-surveyor-sheets-too).
6. Finally, you can commit the new version of the spreadsheet to the repository and push it to the master branch to begin rebuilding the atlas website and PDF document using the new graphs, maps, tables, and interactive widgets.

#### How can I specify which eBird sampling localities (e.g. hotspots) should be excluded from the atlas?

Please note that atlas administrators are generally responsible for this task. If you are not an administrator and detect an error in which eBird sampling protocols should be excluded from reporting rates, please [post an issue on the repository's issue tracker](https://github.com/bird-team/brisbane-bird-atlas/issues/new). To update the sampling protocols used for calculating reporting rates, please follow these instructions:
1. Clone the repository to your computer.
2. Open _data/localities/exclude-locality-list.xlsx_ spreadsheet file in Microsoft Excel (or similar program).
3. Add the eBird locality identifier (e.g. `L2559475`) for the locality which should be excluded to the first column.
4. Save and close the spreadsheet file.
5. Now you will need to [remake the atlas' graphs, maps, tables, and interactive widgets and push them to the atlas' online storage](https://github.com/bird-team/brisbane-bird-atlas/wiki/Frequently-asked-questions#how-can-i-remake-all-of-the-the-species-graphs-maps-tables-and-interactive-widgets-and-the-surveyor-sheets-too).
6. Finally, you can commit the new version of the spreadsheet to the repository and push it to the master branch to begin rebuilding the atlas website and PDF document using the new graphs, maps, tables, and interactive widgets.

#### How can I specify which eBird breeding activity codes should be used for reporting breeding?

Please note that atlas administrators are generally responsible for this task. If you are not an administrator and detect an error in which eBird activity codes should be used to monitor breeding activity, please [post an issue on the repository's issue tracker](https://github.com/bird-team/brisbane-bird-atlas/issues/new). To update the activity codes used to monitor breeding, please follow these instructions:
1. Clone the repository to your computer.
2. Open YAML _data/parameters/parameters.yml_ configuration file in Notepad (or similar plain text editing program).
3. The `records` field contains parameters that correspond to the species' eBird records, and the subfield `breeding_activity_names` contains codes for records that observed breeding (e.g. `NY`). Now, change the activity codes as desired.
4. Save and close the YAML _data/parameters/parameters.yml_ configuration file.
5. Now you will need to [remake the atlas' graphs and push them to the atlas' online storage](https://github.com/bird-team/brisbane-bird-atlas/wiki/Frequently-asked-questions#how-can-i-remake-all-of-the-the-species-graphs-maps-tables-and-interactive-widgets-and-the-surveyor-sheets-too).
6. Finally, you can commit the new version of the spreadsheet to the repository and push it to the master branch to begin rebuilding the atlas website and PDF document using the new graphs.

#### How can I specify the minimum number of total checklists required for a grid cell to be considered adequately sampled for reporting rate calculations?

Please note that atlas administrators are generally responsible for this task. If you are not an administrator and believe the current threshold is inappropriate, please [post an issue on the repository's issue tracker](https://github.com/bird-team/brisbane-bird-atlas/issues/new). To update the threshold, please follow these instructions:
1. Clone the repository to your computer.
2. Open YAML _data/parameters/parameters.yml_ configuration file in Notepad (or similar plain text editing program).
3. The `maps` field contains parameters that correspond to the species' maps and interactive widgets, and the subfield `minimum_required_checklists` contains the minimum number of total checklists required for a grid cell to be considered adequately sampled for calculating reporting rates. Now, change the threshold as desired.
4. Save and close the YAML _data/parameters/parameters.yml_ configuration file.
5. Now you will need to [remake the atlas' maps and interactive widgets and push them to the atlas' online storage](https://github.com/bird-team/brisbane-bird-atlas/wiki/Frequently-asked-questions#how-can-i-remake-all-of-the-the-species-graphs-maps-tables-and-interactive-widgets-and-the-surveyor-sheets-too).
6. Finally, you can commit the new version of the spreadsheet to the repository and push it to the master branch to begin rebuilding the atlas website and PDF document using the new maps and interactive widgets.

#### How can I specify the minimum number of total sampling events required for a grid cell to be considered adequately sampled for species' detection?

Please note that atlas administrators are generally responsible for this task. If you are not an administrator and believe the current threshold is inappropriate, please [post an issue on the repository's issue tracker](https://github.com/bird-team/brisbane-bird-atlas/issues/new). To update the threshold, please follow these instructions:
1. Clone the repository to your computer.
2. Open YAML _data/parameters/parameters.yml_ configuration file in Notepad (or similar plain text editing program).
3. The `maps` field contains parameters that correspond to the species' maps and interactive widgets, and the subfield `minimum_required_events` contains the minimum number of total sampling events required for a grid cell to be considered adequately sampled for detection. Now, change the threshold as desired.
4. Save and close the YAML _data/parameters/parameters.yml_ configuration file.
5. Now you will need to [remake the atlas' maps and interactive widgets and push them to the atlas' online storage](https://github.com/bird-team/brisbane-bird-atlas/wiki/Frequently-asked-questions#how-can-i-remake-all-of-the-the-species-graphs-maps-tables-and-interactive-widgets-and-the-surveyor-sheets-too).
6. Finally, you can commit the new version of the spreadsheet to the repository and push it to the master branch to begin rebuilding the atlas website and PDF document using the new maps and interactive widgets.

#### How can I specify (or change) the name of an atlas grid cell?

Please note that atlas administrators are generally responsible for this task. If you are not an administrator and believe that a sampling grid cell has been given an inappropriate name, please [post an issue on the repository's issue tracker](https://github.com/bird-team/brisbane-bird-atlas/issues/new). To update the name for a grid cell, please follow these instructions:
1. Clone the repository to your computer.
2. Open the _data/grid/grid-metadata.xlsx_ spreadsheet file in Excel (or similar spreadsheet editing program).
3. Find the row which corresponds to the grid cell of interest.
4. Edit the text in the "name" column to the desired name for the grid cell.
5. Save and close the _data/grid/grid-metadata.xlsx_ spreadsheet file.
6. Now you will need to [remake the atlas' interactive widgets and surveyor sheets and push them to the atlas' online storage](https://github.com/bird-team/brisbane-bird-atlas/wiki/Frequently-asked-questions#how-can-i-remake-all-of-the-the-species-graphs-maps-tables-and-interactive-widgets-and-the-surveyor-sheets-too).
7. Finally, you can commit the new version of the spreadsheet to the repository and push it to the master branch to begin rebuilding the atlas website and PDF document using the new interactive widgets.

#### How can I specify (or change) the checklist, kilometre, or minute target for an atlas grid cell?

Please note that atlas administrators are generally responsible for this task. If you are not an administrator and believe that a sampling grid cell has been given an inappropriate target, please [post an issue on the repository's issue tracker](https://github.com/bird-team/brisbane-bird-atlas/issues/new). To update the targets for a grid cell, please follow these instructions:
1. Clone the repository to your computer.
2. Open the _data/grid/grid-metadata.xlsx_ spreadsheet file in Excel (or similar spreadsheet editing program).
3. Find the row which corresponds to the grid cell of interest.
4. Edit the numbers in the "checklist_target", "minute_target", "km_target" columns to the change the checklist, minute, and kilometre targets as desired.
5. Save and close the _data/grid/grid-metadata.xlsx_ spreadsheet file.
6. Now you will need to [remake the atlas' surveyor sheets and push them to the atlas' online storage](https://github.com/bird-team/brisbane-bird-atlas/wiki/Frequently-asked-questions#how-can-i-remake-all-of-the-the-species-graphs-maps-tables-and-interactive-widgets-and-the-surveyor-sheets-too).
7. Finally, you can commit the new version of the spreadsheet to the repository and push it to the master branch to save these changes.

#### How can I specify (or change) the description of an atlas grid cell?

Please note that atlas administrators are generally responsible for this task. If you are not an administrator and believe that a sampling grid cell has been given an inappropriate description, please [post an issue on the repository's issue tracker](https://github.com/bird-team/brisbane-bird-atlas/issues/new). To update the description for a grid cell, please follow these instructions:
1. Clone the repository to your computer.
2. Open the _data/grid/grid-metadata.xlsx_ spreadsheet file in Excel (or similar spreadsheet editing program).
3. Find the row which corresponds to the grid cell of interest.
4. Edit the text in the "description" column to the desired text for the grid cell.
5. Save and close the _data/grid/grid-metadata.xlsx_ spreadsheet file.
6. Now you will need to [remake the atlas' surveyor sheets and push them to the atlas' online storage](https://github.com/bird-team/brisbane-bird-atlas/wiki/Frequently-asked-questions#how-can-i-remake-all-of-the-the-species-graphs-maps-tables-and-interactive-widgets-and-the-surveyor-sheets-too).
7. Finally, you can commit the new version of the spreadsheet to the repository and push it to the master branch to save these changes.

#### How can I change the type of map displayed in a surveyor sheet?

Please note that atlas administrators are generally responsible for this task. If you are not an administrator and believe that text on the surveyor sheets should be changed, please [post an issue on the repository's issue tracker](https://github.com/bird-team/brisbane-bird-atlas/issues/new). To change the map in a surveyor sheet, please follow these instructions:
1. Clone the repository to your computer.
2. Open the _data/grid/grid-metadata.xlsx_ spreadsheet file in Excel (or similar spreadsheet editing program).
3. Find the row which corresponds to the grid cell of interest.
4. Edit the text in the "map_type" column to the desired map type for the grid cell. Available map types include: `terrain`, `satellite`, `roadmap`, and `hybrid`.
5. Save and close the _data/grid/grid-metadata.xlsx_ spreadsheet file.
6. Now you will need to [remake the atlas' surveyor sheets and push them to the atlas' online storage](https://github.com/bird-team/brisbane-bird-atlas/wiki/Frequently-asked-questions#how-can-i-remake-all-of-the-the-species-graphs-maps-tables-and-interactive-widgets-and-the-surveyor-sheets-too).
7. Finally, you can commit the new version of the spreadsheet to the repository and push it to the master branch to save these changes.

#### How can I alter the formatting of the checklists in the surveyor sheets?

Please note that atlas administrators are generally responsible for this task. If you are not an administrator and believe that the checklist tables in the surveyor sheets are not aligned correctly, please [post an issue on the repository's issue tracker](https://github.com/bird-team/brisbane-bird-atlas/issues/new). To update the appearance of the checklist tables in the surveyor sheets, please follow these instructions:
1. Clone the repository to your computer.
2. Open the _data/parameters/parameters.yml_ YAML file in Atom (or preferred text editing program).
3. The parameters that control the appearance of the checklist table are under the `surveyor_sheets` and `checklist` keys. These can be used to control the number of pages that the table should be spread across (i.e. `number_of_pages`), the padding to align the table with the top of the page (i.e. `vertical_spacing`), padding to align the table to the centre of the page using padding for the left (i.e. `left_margin`) and right (i.e. `right_margin`) margins.
4. Save and close the _data/parameters/parameters.yml_ YAML file.
5. Now you will need to [remake the atlas' surveyor sheets and push them to the atlas' online storage](https://github.com/bird-team/brisbane-bird-atlas/wiki/Frequently-asked-questions#how-can-i-remake-all-of-the-the-species-graphs-maps-tables-and-interactive-widgets-and-the-surveyor-sheets-too).
6. Finally, you can commit the new version of the parameters to the repository and push it to the master branch to save these changes.

#### How can I customize the appearance of the imagery in the surveyor sheets?

Please note that atlas administrators are generally responsible for this task. If you are not an administrator and believe that the imagery in the surveyor sheets are not aligned correctly, please [post an issue on the repository's issue tracker](https://github.com/bird-team/brisbane-bird-atlas/issues/new). To update the appearance of the imagery in the surveyor sheets, please follow these instructions:
1. Clone the repository to your computer.
2. Open the _data/parameters/parameters.yml_ YAML file in Atom (or preferred text editing program).
3. The parameters that control the appearance of the images are under the `surveyor_sheets` and `maps` keys. These can be used to control the size of the images in inches (i.e. `width` and `height`), the zoom level of the imagery (`zoom_level`, with greater values resulting in greater zoom levels).
4. Save and close the _data/parameters/parameters.yml_ YAML file.
5. Now you will need to [remake the atlas' surveyor sheets and push them to the atlas' online storage](https://github.com/bird-team/brisbane-bird-atlas/wiki/Frequently-asked-questions#how-can-i-remake-all-of-the-the-species-graphs-maps-tables-and-interactive-widgets-and-the-surveyor-sheets-too).
6. Finally, you can commit the new version of the parameters to the repository and push it to the master branch to save these changes.

#### How can I change the text which appears on the last page of the surveyor sheets?

Please note that atlas administrators are generally responsible for this task. If you are not an administrator and believe that text on the surveyor sheets should be changed, please [post an issue on the repository's issue tracker](https://github.com/bird-team/brisbane-bird-atlas/issues/new). To change the text in the surveyor sheets, please follow these instructions:
1. Clone the repository to your computer.
2. Open the _templates/surveyor-sheet.Rmd_ Rmarkdown file in Atom (or preferred text editing program).
3. Scroll to the end of the document. The plain English text (i.e. text that is not a latex command, such as `\vfill\null\columnbreak`, or R code) can be changed as desired to update the text. To change existing headers or insert new headers, refer to the `\section{}` and `subsection{}` latex commands. To specify which text should start on the second column of the page, place the ``\vfill\null\columnbreak` command before the text which should appear at the start of the second column.
4. Save and close the _templates/surveyor-sheet.Rmd_ Rmarkdown file.
5. Now you will need to [remake the atlas' surveyor sheets and push them to the atlas' online storage](https://github.com/bird-team/brisbane-bird-atlas/wiki/Frequently-asked-questions#how-can-i-remake-all-of-the-the-species-graphs-maps-tables-and-interactive-widgets-and-the-surveyor-sheets-too).
6. Finally, you can commit the new version of the parameters to the repository and push it to the master branch to save these changes.

#### How can I update the underlying data used for calculating reporting rates by different vegetation types?

Please note that atlas administrators are generally responsible for this task. If you are not an administrator and believe that the vegetation data require updating, please [post an issue on the repository's issue tracker](https://github.com/bird-team/brisbane-bird-atlas/issues/new). To update the data, please follow these instructions:
1. Clone the repository to your computer.
2. Navigate to the _data/vegetation_ directory.
3. Delete the zipfile inside this directory.
4. Copy the new vegetation data (in shapefile format) into this directory.
5. Update the atlas' parameters to ensure that the atlas codebase reads the vegetation class names from the correct column in the shapefile's attribute table. To do this, open the YAML _data/parameters/parameters.yml_ configuration file in Notepad (or similar plain text editing program), look for the `vegetation`, and then change the value associated with the `class_column_name` subfield to the correct column name in the new data. Next, save and close the  YAML _data/parameters/parameters.yml_ configuration file.
6. Create a new new zipfile using the new vegetation shapefile data (typically files with the `.shp`, `.prj`, `.shx`, and `.dbf` extensions).
7. Now you will need to [remake the atlas' graphs and push them to the atlas' online storage](https://github.com/bird-team/brisbane-bird-atlas/wiki/Frequently-asked-questions#how-can-i-remake-all-of-the-the-species-graphs-maps-tables-and-interactive-widgets-and-the-surveyor-sheets-too).
8. Finally, you can commit the new version of the spreadsheet to the repository and push it to the master branch to begin rebuilding the atlas website and PDF document using the new graphs.

#### How can I update the underlying data used for calculating reporting rates by elevation?

Please note that atlas administrators are generally responsible for this task. If you are not an administrator and believe that the elevation data require updating, please [post an issue on the repository's issue tracker](https://github.com/bird-team/brisbane-bird-atlas/issues/new). To update the data, please follow these instructions:
1. Clone the repository to your computer.
2. Navigate to the _data/elevation_ directory.
3. Delete the [ESRI Grid data](http://desktop.arcgis.com/en/arcmap/10.3/manage-data/raster-and-images/esri-grid-format.htm) inside this directory (typically files with the `.grd`, `.gri`, and `.vrt` extensions).
4. Copy the new elevation data (in ESRI Grid format) into this directory.
5. Now you will need to [remake the atlas' graphs and push them to the atlas' online storage](https://github.com/bird-team/brisbane-bird-atlas/wiki/Frequently-asked-questions#how-can-i-remake-all-of-the-the-species-graphs-maps-tables-and-interactive-widgets-and-the-surveyor-sheets-too).
6. Finally, you can commit the new version of the spreadsheet to the repository and push it to the master branch to begin rebuilding the atlas website and PDF document using the new graphs.

#### How can I change the names of the different vegetation classes?

Please note that atlas administrators are generally responsible for this task. If you are not an administrator and believe that a vegetation class has been given an inappropriate name, please [post an issue on the repository's issue tracker](https://github.com/bird-team/brisbane-bird-atlas/issues/new). To update the name for a vegetation class, please follow these instructions:
1. Clone the repository to your computer.
2. Navigate to the _data/vegetation_ directory.
3. Unzip the zipfile inside this directory.
4. Open the dBASE file inside the directory (i.e. the file with the `.dbf` extension) using Excel (or similar spreadsheet editing program).
5. Find the row which corresponds to the vegetation class of interest.
6. Edit the text in the column that corresponds to the name of the vegetation class. You can find this out by opening the _data/parameters/parameters.yml_ file in Notepad (or similar plain text editing program), looking for the `vegetation`, and then observing the value associated with the `class_column_name` subfield.
7. Save and close the dBASE file.
8. Delete the zipfile inside this directory, and create a new zipfile using the vegetation shapefile data (typically files with the `.shp`, `.prj`, `.shx`, and `.dbf` extensions).
9. Now you will need to [remake the atlas' graphs and push them to the atlas' online storage](https://github.com/bird-team/brisbane-bird-atlas/wiki/Frequently-asked-questions#how-can-i-remake-all-of-the-the-species-graphs-maps-tables-and-interactive-widgets-and-the-surveyor-sheets-too).
10. Finally, you can commit the new version of the spreadsheet to the repository and push it to the master branch to begin rebuilding the atlas website and PDF document using the new graphs.

#### Where can I get the raw data that underpins the atlas?

The atlas uses a copy of the [eBird database](https://ebird.org) that only contains records for the Brisbane region. Although the exact version of the data used by the atlas can be downloaded from the [_data/records_ directory](https://github.com/bird-team/brisbane-bird-atlas/tree/master/data/records), we highly recommend that you download the latest version of the [eBird database](https://ebird.org/science/download-ebird-data-products) for your own work.

#### How can I incorporate my personal observations to the atlas?

The atlas is designed to work exclusively with [eBird](https://ebird.org/) data. As such, the atlas cannot display observation data that is not present in the [eBird database](https://ebird.org/science/download-ebird-data-products). We kindly request that you [create an eBird account](https://secure.birds.cornell.edu/cassso/account/create?service=https://ebird.org/login/cas?portal=ebird) and submit your data to the eBird database. Please note that we only update the copy of the eBird database used for making species' maps, graphs, and tables once every few months or so, and so it might be a few months before your data appears in the atlas.

#### How can I update the atlas with a new version of the eBird data set?

Please note that the update process should only be attempted by an atlas administrator. To update the atlas with a new version of the eBird data base:
1. Clone the atlas repository to your computer.
2. Fetch a copy of the atlas build environment by executing the command `make pull_image`.
3. Download a copy of the eBird database for the Brisbane region (in a standard `.txt` format).
4. Since newer versions of the eBird database can use different column names or conventions (e.g. breeding codes), double check that the column names and conventions used in the new version of the database match those in the current version of the atlas. If the column names or conventions are different, modify the _data/parameters/parameters.yml_ file so that the atlas' codebase can recognize the correct columns.
5. Since newer versions of the eBird database can use different taxonomies (i.e. different scientific names to refer to the same group of organisms), double check that the species' specific names in the "species_scientific_name" column of the _data/species/atlas_list.xlsx_ spreadsheet file match the taxonomy of the newer version of the database. If there have been any taxonomic changes, you will need to update the "species_scientific_name" column of the _data/species/atlas_list.xlsx_ spreadsheet file to match **exactly** the species' scientific column name in the eBird data set.
6. Compress the new eBird database file into a `.zip` archive.
7. Delete the older version of the eBird data base (i.e. the `.zip` file in the _data/records_ directory).
8. Copy the zipped version of the new eBird database into the _data/records_ directory.
9. Now you will need to [remake all the atlas graphs, maps, tables, widgets, and surveyor sheets and push them to the atlas' online storage](https://github.com/bird-team/brisbane-bird-atlas/wiki/Frequently-asked-questions#how-can-i-remake-all-of-the-the-species-graphs-maps-tables-and-interactive-widgets-and-the-surveyor-sheets-too).
10. Finally, you can commit the new version of the database to the repository and push it to the master branch to begin rebuilding the atlas website and PDF document using updated graphs, maps, tables, and interactive widgets.

#### Where is the atlas backed up?

A complete back up of the atlas can be found in a [GitLab repository](https://gitlab.com/bird-team/brisbane-bird-atlas-backup). Please note that this repository is private and so cannot be viewed without authorization from one of the atlas administrators.

#### I get an error when I try pushing new assets?

Please note that atlas administrators are generally responsible for this task. If you are not an administrator and believe that the elevation data require updating, please [post an issue on the repository's issue tracker](https://github.com/bird-team/brisbane-bird-atlas/issues/new). First, please verify that you have the `.Renviron` file located in your `$(USERPROFILE)` location (or `$(HOME)` location for Linux systems). Second, if you receive a message that contains the error code `WebDav; RFC 4918` then there was an issue uploading the assets in a previos attempt to upload the assets. To fix this, please open the GitHub data releases, click the "Edit release" buttons, and manually delete the files in the [atlas' primary storage](https://github.com/bird-team/brisbane-bird-atlas/releases/tag/v.0.0.1) (i.e. `assets-maps.zip`, `assets-figures.zip`, `assets-graphs.zip`, `assets-widgets.zip`, `assets-surveyor-sheets.zip`) and the [atlas' surveyor sheet storage](https://github.com/bird-team/brisbane-bird-atlas/releases/tag/v.0.0.2) which have a red cross next to them.

#### As an atlas administrator, what programs and files will I need on my computer?

Atlas administrators will need the following programs installed to edit files locally and push changes to the repository: (i) [Atom](https://atom.io/) (or other text editor) and (ii) [GitHub client](https://desktop.github.com/) (or other Git interface). To make local previews of the atlas or build assets locally, administrators will also need, in addition to the previous programs, (iii) the [Docker client](https://www.docker.com/get-started), and (iv) [Cygwin](https://www.cygwin.com/) installed (only if using Windows). To push assets to the repository's online storage, in addition to the previous programs, administrators will also need (v) the `.Renviron` file with GitHub and Google tokens (this can be obtained by emailing one of that atlas administrators) copied into their "My Documents" folder (or equivalent on other operating systems).

#### What license is this project distributed under?

This atlas is licensed under [GNU General Public License (GPL version 3)](https://github.com/bird-team/brisbane-bird-atlas/blob/master/LICENSE).
