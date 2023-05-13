This piece of code can be used for any kind of context command within the project, just make sure the very top consts are pointing to correct directory. File with this code has to be created in the Interaction/Context and in corresponding subfolder like Global.

***

**NOTE**: By default `enabled` variable is set to false.

To make context command for a message change `.setType(ApplicationCommandType.User)` to `.setType(ApplicationCommandType.Message)`.

```
const { ContextMenuCommandBuilder, ApplicationCommandType } = require('discord.js');
const { PermissionFlagsBits } = require('discord-api-types/v9');
const log = require('../../../Addons/Logger');
const path = require('path');
const { EmojiEnums, GuildEnums } = require('../../../Addons/Enums');
const { InteractionError } = require('../../../Addons/Classes');

const fileName = path.basename(__filename).slice(0, -3);

module.exports = {
    enabled: false,
    guild: GuildEnums.GLOBAL,
    data: new ContextMenuCommandBuilder()
        .setName(fileName)
        .setType(ApplicationCommandType.User)
        .setDefaultMemberPermissions(PermissionFlagsBits.Administrator),

    async execute(interaction, message) {
        try {

            // Create reply to defer the command execution.
            const reply = await interaction.reply({ content: `${EmojiEnums.LOADING} Preparing reseponse...`, ephemeral: true });

            // Log with interaction arguments.
            log.debug('Arguments:', message);

            // Fake delay to appear as if the bot is doing something 😂
            await new Promise((resolve) => setTimeout(resolve, 1000));

            // Edit the reply
            await reply.edit({ content: `${fileName} response is handled correctly.` });

        } catch (error) {
            new InteractionError(interaction, fileName).issue(error);
        }
    }
};
```