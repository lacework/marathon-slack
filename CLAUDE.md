# Marathon Slack

Node.js service that listens to Marathon's Event Bus and sends notifications to Slack via webhooks.

## Development Process

For ALL coding tasks, follow this process:

1. **Implement** - Make the requested changes
2. **Review** - After implementation, spawn a code-reviewer subagent to review all changes for:
   - Bugs and logic errors
   - Security vulnerabilities
   - Performance issues
   - Test coverage gaps
3. **Address** - Fix any critical findings before marking the task complete

Never skip the review step. This applies to all entry points (CLI, IDE, worktrees).

## Project Structure

- `index.js` - Main entry point, sets up Marathon event bus client
- `lib/SlackHandler.js` - Handles Slack message formatting and sending

## Environment Variables

- `SLACK_WEBHOOK_URL` (required) - Slack incoming webhook URL
- `SLACK_CHANNEL` - Target channel (default: #marathon)
- `SLACK_BOT_NAME` - Bot display name (default: Marathon Event Bot)
- `MARATHON_HOST` - Marathon server (default: master.mesos)
- `MARATHON_PORT` - Marathon port (default: 8080)
- `MARATHON_PROTOCOL` - http or https (default: http)
- `EVENT_TYPES` - Comma-separated event types to listen for
