The repository to which this wiki is attached is a template for creating documents in the environment of GitHub. This side of the wiki explains especially how to upload and link images into your document. Use the template repository for creating your own documents and repositories. 

For further information about GitHub visit: [ASKnet GitHub Guidance](https://asknet-open-training.github.io/Github-Guidance/)

# 1. Choose the template repository
   - Navigate to the template repository [`OER_documents_template`](https://github.com/ASKnetCommunity/OER_documents_template/tree/main)
   - Click on `Use this template`
   - Choose `Create a new repository  


     <p align="center" width="100%"><img width="800" alt="using a template repository" src="images/use_template.png"></p>  


# 2. Create your repository
  - Give your repository a meaningful name
  - Choose `Public` 
  - Click on `Create repository`  

      <p align="center" width="100%"><img width="600" alt="creating the repository" src="images/create_repo.jpg"></p>  


# 3. Create your document
   - Give your document a meaningful name (following image, first row, pink highlighted)
   - Write your document (by using markdown syntax) inside here and **delete the rest of this text**
   - Save your document by clicking on the green `Commit changes...` - button (following image, first row, right hand)
   - It is advisable to briefly describe in the text field for the `Commit message` (especially if you work in a collaborative environment) what you did
   - Click the green `Commit changes` - button  

      <p align="center" width="100%"><img width="800" alt="creating the document" src="images/create_doc.png"></p>  


# 4. Integragte images in your document
   - Navigate to the `images`-folder
   - Click on `Add file` - dropdown
   - Choose `Upload files`  

      <p align="center" width="100%"><img width="800" alt="uploading an image" src="images/upload_image.png"></p>
  

   - Drag and drop your images on the intended area
   - the files for the upload will be displayed underneath that area
   - click the green `Commit changes` - button  


     <p align="center" width="100%"><img width="800" alt="uploading an image step 2" src="images/upload_image2.png"></p>  


   - Navigate back to your document
   - Navigate to the part of your text where the image should appear
   - Copy and paste the following line of code:
     ```
     ![describing text for your image](/images/file_name.jpg)
     ```
     - This code gives your image a descirbing alternative short text, or name (important in case the image cant be pictured)
     - provides the path to where the image is saved (in the `images`-folder)
     - tells which one to choose (in case there are more than one images in the folder).
     - Don't forget to choose the right file type behind the `.`(png, jpg, etc.)  


**Note: Please use images with less file sizes, they should not go beyond 500 KB (= 0.5 MB).** :+1:  
You can use Gimp, Inkscape or online tools like [resizepixel](https://www.resizepixel.com/) to crop images and reduce the file size.

Another way to integrated images in a markdown document is by using the HTML-image tag. The HTML tag has the advantage of setting a specific width.
```
<img width="800" alt="description" src="image.jpg">
```
**Note: Never use a space character in your file name! Use `-` or `_` to spereate words in your file.**


# 5. Information about Markdown Language

"Markdown is a lightweight markup language for creating formatted text using a plain-text editor. John Gruber created Markdown in 2004 as a markup language that is appealing to human readers in its source code form. Markdown is widely used in blogging, instant messaging, online forums, collaborative software, documentation pages, and readme files." (cited from [Wikipedia](https://en.wikipedia.org/wiki/Markdown))

### Some basic markdown syntax

`# First level Headline `

`## Second level headline`

`### Third level headline `

Please use different **hierarchy levels of headlines** to structure your document!  

* `**This is bold text** `
* **This is bold text**  
* `_This text is italicized_ `   
* _This text is italicized_  

For more informations about basic writing and formatting syntax please visit [GitHub: formatting syntax](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)

For further information about GitHub visit: [ASKnet GitHub Guidance](https://asknet-open-training.github.io/Github-Guidance/) (this is how you embed links) 
