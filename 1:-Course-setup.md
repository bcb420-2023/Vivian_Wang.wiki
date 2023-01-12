## Objectives
* Set up my repository in the bcb420-2023 github organization, then set up Student Wiki.
* Set up Docker.

## Duration
**Estimated duration:** 1.5 hr | **Actual duration:*2* <br>
**Date started:** 1/07/23 | **Date completed:*1/12/23*

## Procedure
* Submitted issue in the Student Wiki repo to request to be added to the organization. Accepted invitations.
* Set up Student Wiki in my repo according to [instructions](https://bcb420-2023.github.io/General_course_prep/wiki.html): created/modified Home, Journal, Insights!, and footer CC license. 
* Started course journal with this first entry. Also created a page to be used as a template for future journal entries.
* Added links to my wiki and repo to main Student Wiki page.
* Downloaded and installed Docker. Created an account.
* Pulled image from bcb420 Dockerfile using the command:
`docker run -e PASSWORD=changeit --rm -v ${PWD}:/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2022`

## Results
* risserlin/bcb420-base-image now in local Docker repo.

## Conclusion + outlook