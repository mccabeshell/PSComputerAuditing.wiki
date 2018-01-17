The Tools and Controllers concept is not originally mine. For information on  please refer to Manning Publications book "Learn PowerShell Scripting in a Month of Lunches" by Don Jones and Jeffery Hicks [ISBN 9781617295096]
***


The Cmdlets in this repository are to be considered tools. They should work against 1 computer or many, localhost or remote, domain joined or work group. A controller script should then be created to utilise these tools but this would be environment specific so are outside the scope of this project.

For example, an AD environment controller script might get a list of all computers computers from AD and pass them in to one or more of these cmdlets to quickly and easily get audit/inventory information for hundreds or thousands of computers. Equally, the list of computers might come from a text file or CSV. Again, filtering or output should be determined by the controller script. You might need one to tell you what work needs doing in the environment and so filter to specific conditions. Alternatively, the information gathered may be output to CSV, html, etc. so that it can be sent to management as part of a Security audit or report.

While outside the specific scope of this project, controller scripts are welcome to be added but please make sure this is obvious in any file names or comments. 