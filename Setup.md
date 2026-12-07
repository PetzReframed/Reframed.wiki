# Set-up and deployment

[Documentation](Home)

Use these guides to run the game locally, prepare its assets or deploy it with Docker.

To configure a server, copy `.env.example` to `.env`. For menu keys, accepted values and examples, see [Game controls and player defaults](Setup-Deployment-Settings#game-controls-and-player-defaults). For host folders and permissions, see [Data and log folders](Setup-Docker#data-and-log-folders).

| Page | Contents |
| --- | --- |
| [Running the game and managing assets](Setup-Assets-And-Running) | Local startup, asset imports, manifests, bundle validation and portability. |
| [Environment names for local set-up](Setup-Environment) | Environment variables that point tools and tests to files outside the repository. |
| [Deployment settings](Setup-Deployment-Settings) | How `.env` configures startup, game controls, crash reports, rehoming, intro pages, menus and the game chooser. |
| [Docker deployment](Setup-Docker) | Packaging prepared assets in the Docker image, configuring the reverse proxy, checking service health and persisting data. |
| [Game builds and Mods validation](Setup-Ci) | GitHub workflows for asset-free checks, container builds and publication, Mods validation and announcements. |
| [Browser dependencies](Setup-Browser-Dependencies) | Pinned browser libraries and build tools, their licences and refresh commands. |
| [The GitHub wiki](Setup-Wiki) | How to generate and publish the wiki, including page names, links, initial setup and local builds. |
