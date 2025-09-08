● This is a Docker containerization project for Claude Code - it provides a way to run Anthropic's Claude Code CLI tool in a containerized environment. Here's what it
   does:

  Purpose: Creates a portable, isolated environment for running Claude Code without needing to install it directly on the host system.

  Key Components:
  - Dockerfile: Builds an Ubuntu-based image with Node.js and Claude Code CLI pre-installed
  - docker-compose setup: Manages the container with proper volume mounts and environment configuration
  - Launch script (claude-up.sh): Convenient wrapper that:
    - Mounts any project directory into the container at /app
    - Persists Claude settings in ~/.claude-settings on the host
    - Handles user permissions to avoid file ownership issues
    - Supports --yolo mode for skipping permission checks
    - Allows custom container naming with --name flag

  Benefits: This setup allows developers to use Claude Code on any project without installation dependencies, while maintaining persistent settings and proper file
  permissions between host and container.

  The recent commits show evolution toward supporting multiple concurrent Claude instances with different container names.
