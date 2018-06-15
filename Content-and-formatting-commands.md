The atlas is developed using [Bookdown](https://bookdown.org/yihui/bookdown/). As a consequence, changes to its content are made by editing rmarkdown files (i.e. files that end in ".Rmd", such as _acknowledgements.Rmd_). The [rmarkdown format](https://rmarkdown.rstudio.com)---an extension of the [markdown format](https://www.markdownguide.org/)---has commands for formatting text (e.g. making lists, or italicizing, underlining, and bolding text) and inserting content (e.g. images or videos). Below is a cheat-sheet detailing the standard rmarkdown commands.

<object data="https://www.rstudio.com/wp-content/uploads/2015/02/rmarkdown-cheatsheet.pdf" type="application/pdf" width="700px" height="700px">
<embed src="https://www.rstudio.com/wp-content/uploads/2015/02/rmarkdown-cheatsheet.pdf">
This browser does not support PDFs. Please download the PDF to view it: <a href="https://www.rstudio.com/wp-content/uploads/2015/02/rmarkdown-cheatsheet.pdf">Download PDF</a>.</p>
</embed>
</object>

The atlas also provides extra commands for formatting text that are specific to the atlas (e.g. specifying the location of the reference list). These commands must specified using the following format, where the command is enclosed in triple back-ticks and `{r}` follows the first set of triple back-ticks:

    ```{r}
    reference_list()
    ```

The commands are listed below.

*  `reference_list`: Insert the complete reference list denoting all cited references in the atlas.
*  `table_of_contents`: Insert the table of contents. This command only affects the document version of the atlas.
*  `clear_page`: Start the following content on a new page. This is commonly placed at the end of a section or chapter to indicate that the next section should start on a new page. This command only affects the document version of the atlas.
* `main_matter`: Start numbering pages using decimal numbers. This should be used to indicate that this page is the first "real" page of the book and marks the end of the front matter. This command only affects the document version of the atlas.
* `back_matter`: Start numbering pages using roman numerals. This should be used to indicate the this page is the first page of the back matter and marks the end of the main matter. This command only affects the document version of the atlas.
* `start_page`: Reset the page counter to one. This command only affects the document version of the atlas.
* `start_two_column_layout`: Start formatting a block of text in a two column format. This command only affects the document version of the atlas.
* `end_two_column_layout`: Stop formatting a block of text in a two column format. This command only affects the document version of the atlas.

Finally, the atlas also provides commands for programmatically inserting headers, images, and widgets. These commands must also be enclosed in triple back-ticks with `{r}` following the first set of back-ticks.

* `species_title`: Insert a title showing the scientific name and common name for the species.
* `render_species_audio`: Insert an audio player to listen to the species' audio links. This command only affects the online website version of the atlas.
* `render_species_graph`: Insert a graph displaying eBird data for the species.
* `render_species_profile`: Insert a profile picture for the species.
* `render_species_table`: Insert a table summarizing eBird and threat status data for the species.
* `render_species_widget`: Insert an interactive widget showing data for the species. This command only affects the online website version of the atlas.
* `render_species_map`: Insert an image of a map showing distribution of eBird records for the species.
