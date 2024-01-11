# Objective
Get started with the BCB420 course by setting up the GitHub account, creating a personal GitHub wiki page, installing Docker, and creating a Docker container and image from the course Docker image. 

### Estimated time to complete
50 minutes

## GitHub account setup
1. Create a GitHub account or sign in using an existing GitHub account
2. Submit an issue to the [Student Wiki Repo](https://github.com/bcb420-2024/Student-Wiki/issues) with my GitHub username
3. Wait to receive an invitation and accept to gain access to the BCB420-2024 organization page
<img width="1508" alt="Screenshot 2024-01-10 at 11 45 58 AM" src="https://github.com/bcb420-2024/Mikael_Gouwtama/assets/71264815/2f92ebee-2d27-4a42-8b52-b77774247d00">

## GitHub Wiki setup
1. Once given access to the BCB420-2024 page, set up a personal Student Wiki page
2. Add a journal entry (this page)
3. Add links to my wiki and repo to the main [Student Wiki page](https://github.com/bcb420-2024/Student-wiki/wiki/BCB420--2024-Student-Wiki)

## Docker Installation and Setup
1. Download and install Docker desktop from the [Docker](https://docs.docker.com/get-docker/) website
> * Selected the Docker desktop for Mac with Apple Silicon since I am using an M1 Macbook
2. Open Terminal and navigate to the directory on my system, where I plan on keeping all your code
> * For example: /Users/mikael/bcb420_code
3. Create a new image and container from the bcb420 Dockerfile by running the following command: 
> * ```docker run -e PASSWORD=changeit  -v "$(pwd)":/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2024-arm64```
> * **-arm64** is added as I am using an Apple Silicon device
4. Navigate to [localhost:8787](http://localhost:8787/) on a web browser
5. Sign in to the Rstudio using the following username and password:
> * Username: ```rstudio```
> * Password: ```changeit```
<img width="1155" alt="Screenshot 2024-01-10 at 7 52 13 PM" src="https://github.com/bcb420-2024/Mikael_Gouwtama/assets/71264815/a6a51138-e0f3-43d9-a373-c791057504a4">

6. Create your first notebook in the docker Rstudio
<img width="1512" alt="Screenshot 2024-01-10 at 7 53 38 PM" src="https://github.com/bcb420-2024/Mikael_Gouwtama/assets/71264815/bbde2b49-3449-4e90-b1c9-17df23714bb4">

7. Save it and find the newly created file on your computer
<img width="912" alt="Screenshot 2024-01-10 at 7 56 32 PM" src="https://github.com/bcb420-2024/Mikael_Gouwtama/assets/71264815/8a67c8a6-d322-415a-8fc5-1d7b55e932c8">

### Important Notes
- Do not forget to add **-arm64** to the terminal command when using an Apple Silicon device
- Do not forget to navigate to the directory on my system, where I plan on keeping all your code. For example, ```cd BCB420_code``` on the terminal command before running the docker run command

## Checklist
- [x] submit issue in the [Student Wiki repo](https://github.com/bcb420-2024/Student-Wiki/issues) with your github name.
- [x] Set up your Student Wiki Page in the repo that you get added to.
- [x] Start your course journal on your repo wiki.
- [x] Add links to your wiki and repo to the main [Student Wiki page](https://github.com/bcb420-2024/Student-Wiki/wiki)
- [x] download and install [dockerLinks to an external site.](https://www.docker.com/products/docker-desktop)
- [x] Create a new image and container from the bcb420 Dockerfile - see - https://hub.docker.com/repository/docker/risserlin/bcb420-base-image
- [x] Document your progress as a new entry in your journal

## Next thing to do
- [ ] Go to basic R review
- [ ] Continue to document the course's journey on my wiki page

# Licence 
This work is licenced under the [Creative Commons International 4.0](https://creativecommons.org/licenses/by/4.0/)
