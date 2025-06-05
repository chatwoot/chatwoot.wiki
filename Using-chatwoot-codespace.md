## Instructions

### Creating Codespace

- Head over to your codespaces section in GitHub and create a codespace for `{you_chatwoot_repo}:{your_branch}`
- GitHub will open up the codespace in VSCode once the build finishes

### Development Workflow
- start rails server by running `make force_run_tunnel` 
- Please not sdk won't be build in this case. use `BUILD_MODE=library bin/vite build` when you want to build sdk to test. you can also test widget interactions by directly loading the url : example : `https://obscure-lamp-pj77jwwp7f67gg-3000.app.github.dev/widget?website_token=cWgyJwiDBgv5Dt3xR53JYZNj`
- load the public URL for port 3000, and your chatwoot instance will be available to test the changes. Go into ports section and click on the URL the first loading for external urls will requires to do a confirmation. do it 3000 (rails) , 3036 (vite) and 8025 (mailhog)
- claude code is available in the environment, you can go into your settings codespace secrets and configure `CLAUDE_CODE_API_KEY` environment variable to avoid having to login to each environment.

### Notes
- You can access the emails using the public URL for Mailhog (port 8025)
- if the public URL fails to load. In codespace port mapping, remove the existing mapping for the port. Add the port again. Make it public and retry again
- When using a ruby debugger, use `overmind connect backend`, or `overmind connect worker`

