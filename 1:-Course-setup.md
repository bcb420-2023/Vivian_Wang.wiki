## Objectives
* Set up my repository in the bcb420-2023 github organization, then set up Student Wiki.
* Set up Docker.

## Duration
**Time estimated:** 1.5 hr | **Time taken:** 2 hr <br>
**Date started:** 1/07/23 | **Date completed:** 1/12/23

## Procedure
* Submitted issue in the Student Wiki repo to request to be added to the organization. Accepted invitations.
* Set up Student Wiki in my repo according to [instructions](https://bcb420-2023.github.io/General_course_prep/wiki.html): created/modified Home, Journal, Insights!, and footer CC license. 
* Started course journal with this first entry. Also created a page to be used as a template for future journal entries.
* Added links to my wiki and repo to main Student Wiki page.
<br> _Note:_ added to both Student Wiki and BCB420 2023 Student Wiki pages, under Student Pages.
* Downloaded and installed Docker. Created an account.
* Pulled image from bcb420 Dockerfile using the command:
`docker run -e PASSWORD=changeit --rm -v ${PWD}:/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2023`

## Results
* risserlin/bcb420-base-image now in local Docker repo.

## Conclusion + outlook
* I think using github and Student Wiki to organize course progress seems very helpful, especially compared to Google Drive (MGY441).
* Docker also looks extremely useful -- I will read up on it and start to familiarize myself with how it works.