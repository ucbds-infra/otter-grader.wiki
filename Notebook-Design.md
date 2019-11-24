### Notebook Design: PDF Generation

Otter-grader uses nb2pdf to generate manual submissions as PDFs. When generating the PDF, the following cells will be included by default:

* Markdown cells
* Code cells with images in the output
* All cells tagged with `include`

If a cell falls within one of the 3 categories listed above but you do not want to include it in the exported PDF, tag the cell with `ignore`. This cell will then not be added to the manual graded PDF.

### Ok-Formatted Tests

You can use [https://oktests.herokuapp.com/](https://oktests.herokuapp.com/) to generate your tests in the ok format. Place all generated test files in the tests directory. 
