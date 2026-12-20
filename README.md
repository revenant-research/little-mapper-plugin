# Little Mapper

Little Mapper gives work a shared memory across the AI assistants people already use. What you start in one assistant, you or a colleague can pick up in any other, with the open questions, decisions and approvals still attached to the work. It is free to use.

## Use it

Connect Little Mapper when your assistant asks, and sign in with your work email. Then talk about work as you normally would: "What needs me?", "Remind me to send Globex the invoice on Friday", "Hand this to Kim with a note", "Ask Sam to decide on the venue", "Start a project for the Globex onboarding", "What is the status of Globex?", "Remember how we did this", "Never delete anything in Stripe". The skill in this plugin tells the assistant what each tool does and when it helps. Your assistant puts work on the record only when you ask.

## What the tools can do

Most tools only read. These ones act:

- **Send email.** Handing work to a colleague, asking someone for a decision, writing to someone, adding people to a project and inviting a collaborator all email the person named. An address that is not on Little Mapper yet gets an invitation.
- **Change access.** Inviting someone gives them access to your company or to one project. An administrator can make another member an administrator. Rules you set change what assistants are allowed to do in other apps, for you or, if you are an administrator, for the whole company.
- **Write to your account.** Saving work, to-dos, projects, maps, rules and the toolkit.

Nothing is deleted, published or paid through these tools. Little Mapper does not act in other apps.

## Data

Your assistant sends Little Mapper what you ask it to save: work, to-dos, messages, decisions, project and map text, and actions in other apps you ask to log. Little Mapper does not read your conversations and watches no other tool. Work you save on the company's record is visible to your colleagues. To-dos and unshared maps are yours alone. Company administrators can see an audit log of which Little Mapper tools were used, by whom, when, and on which shared work. For those calls the log keeps ids and counts, not what you wrote. An action in another app that you ask to log keeps the description you gave it. Privacy policy: https://littlemapper.com/privacy and support: https://littlemapper.com/support

## Install in Claude Code without the directory

```
claude plugin marketplace add revenant-research/little-mapper-plugin
claude plugin install little-mapper@little-mapper
```

## License

MIT. See LICENSE.
