# Multi-Project Management

Claude-Mem automatically identifies and manages memories across multiple projects, ensuring each project's context remains isolated.

## Automatic Project Detection

Claude-Mem identifies projects through:

1. **Git Repository Root**: Detects `.git` directory
2. **Working Directory Path**: Uses current working directory as project identifier
3. **Project Name Inference**: Infers project name from directory name

## Project Isolation

Each project's data remains independent:

- Observations are stored per project
- Sessions are grouped by project
- Context injection only includes memories from the current project

## Working Across Projects

When you switch between multiple projects, Claude-Mem automatically:

1. Detects project switch
2. Loads the new project's context
3. Keeps previous project's memories isolated

## Worktree Support

Claude-Mem supports git worktree, capable of:

- Recognizing the relationship between worktree and parent repository
- Unifying context across parent repository and worktree
- Sharing memories between worktrees

## View All Projects

Browse all projects through the web viewer at http://localhost:37777:

- Filter observations by project
- View session history for each project
- Search memories across projects

## Best Practices

1. **Keep Projects Separate**: Work with each project in an independent directory
2. **Use Git**: Git repositories provide better project identification
3. **Clear Naming**: Use descriptive project directory names

## Next Steps

- [Getting Started](/usage/getting-started) - Learn the basic workflow
- [Web Viewer](/usage/web-viewer) - Visually browse project memories