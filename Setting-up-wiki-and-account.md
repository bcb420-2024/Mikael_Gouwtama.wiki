# Objective
Get started with the BCB420 course by setting up the GitHub account, creating a personal GitHub wiki page, installing Docker, and creating a Docker container and image from the course Docker image.

#### Estimated time to complete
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

##
