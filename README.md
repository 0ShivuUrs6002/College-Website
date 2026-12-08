# ABC College Website

Four-page HTML/CSS lab project for Experiment 3. Jenkins pipeline definition is in `Jenkinsfile`. The handout's GitHub webhook requires an externally reachable Jenkins endpoint; a `localhost` URL cannot receive GitHub deliveries.

The provided Jenkinsfile uses `sh`, so it is compatible with the macOS/Linux environment here. On Windows agents, use `bat` commands instead.
