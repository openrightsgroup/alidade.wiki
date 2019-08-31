
# Progress

* Step editor enhancements (create/edit/delete/reorder) :: **done**
* Slide editor enhancements :: **done**
  * create/edit/delete/reorder 
  * Move between steps 
* Content import/export :: **done**
  * saves all page/step/slide information to a yaml file
  * Can load page/step/slide information from a yaml file
* PDF rendering enabled :: **done**
  * required installation of php-mbstring and php-dom packages
* Added form markup doc (in github wiki)

# Issues

* PDF output has a lot of hard-coded content (duplicating some of the slide text from the database).
* In order to add routing instructions to a slide, the system needs to be able to understand and present the form fields that are present.  Currently, the form fields are part of the markup for a slide, and their names and available options are not easily available in the slide transition code.  Should we add form design to the slide editor, allowing the system to store structured information for the form fields?

* slide.php view contains hard-coded content for some slides (this should be moved into the content itself)