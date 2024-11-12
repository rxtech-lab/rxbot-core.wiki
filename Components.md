## Command and Command Buttons
`rx-bot` supports most of the HTML components in React. However, some specific components targeted for the Bot platform are also supported.
```tsx
import { CommandButton, Command } from "@rx-lab/core";
<Command />
<CommandButton />
```

Commands will be rendered as inline links in Telegram, for example:
![CleanShot 2024-11-12 at 16 40 20@2x](https://github.com/user-attachments/assets/564da9dc-8856-4ccb-beb5-00adb192d9ff)

Command Buttons will be rendered as inline buttons in Telegram, for example:
![CleanShot 2024-11-12 at 16 40 53@2x](https://github.com/user-attachments/assets/fcf3f224-5812-4dec-8678-5db743f857ae)