The atlas is developed using [Bookdown](https://bookdown.org/yihui/bookdown/). As a consequence, you can change its content by editing [rmarkdown files](https://rmarkdown.rstudio.com) (i.e. files that end in ".Rmd", such as _acknowledgements.Rmd_). The [rmarkdown format](https://rmarkdown.rstudio.com)---an extension of the [markdown format](https://www.markdownguide.org/)---has commands for formatting text (e.g. making lists, italicizing text, underlining text, bolding text, and adding hyperlinks) and inserting embedded content (e.g. images or videos). For more information on the [rmarkdown format](https://rmarkdown.rstudio.com), [see here for a cheat-sheet detailing the standard rmarkdown commands](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet).

The atlas also provides special commands for advanced text formatting (e.g. inserting line breaks, inserting a reference list, or inserting maps for a particular species). Please note that these extra commands must specified using a special format, where the command---`reference_list()` in this example---is enclosed in triple back-ticks and `{r}` follows the first set of triple back-ticks:

    ```{r}
    reference_list()
    ```

These special commands are listed below.

*  `render_image()`: Insert an image that is stored in the repository or accessed via a web address. For example: render_image("https://c1.staticflickr.com/5/4815/30949718827_37d6815204_b_d.jpg", caption = "The marshy plains of north east Brisbane. Photo by Louis Backstrom, Kedron Brook Wetlands, 15 Mar 2018")
*  `reference_list()`: Insert the complete reference list denoting all cited references in the atlas.
*  `table_of_contents()`: Insert the table of contents. This command only affects the PDF document version of the atlas.
*  `clear_page()`: Start the following content on a new page. This is commonly placed at the end of a section or chapter to indicate that the next section should start on a new page. This command only affects the PDF document version of the atlas.
* `main_matter()`: Start numbering pages using decimal numbers. This should be used to indicate that this page is the first "real" page of the book and marks the end of the front matter. This command only affects the PDF document version of the atlas.
* `back_matter()`: Start numbering pages using roman numerals. This should be used to indicate the this page is the first page of the back matter and marks the end of the main matter. This command only affects the PDF document version of the atlas.
* `start_page()`: Reset the page counter to one. This command only affects the PDF document version of the atlas.
* `start_two_column_layout()`: Start formatting a block of text in a two column format. This command only affects the PDF document version of the atlas.
* `end_two_column_layout()`: Stop formatting a block of text in a two column format. This command only affects the PDF document version of the atlas.
* `species_title()`: Insert a title showing the scientific name and common name for the current species.
* `render_species_audio()`: Insert an audio player to listen to the audio links associated with the species. This command only affects the online website version of the atlas.
* `render_species_graph()`: Insert a graph displaying eBird data for the species.
* `render_species_badges()`: Insert logos that link to species' accounts on other websites.
* `render_species_profile()`: Insert a profile picture for the species.
* `render_species_table()`: Insert a table summarizing eBird and threat status data for the species.
* `render_species_widget()`: Insert an interactive widget showing data for the species. This command only affects the online website version of the atlas.
* `render_species_map()`: Insert an image of a map showing distribution of eBird records for the species.
