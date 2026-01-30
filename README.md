# Death Feed Free v1.0.0

Free AI-powered death commentary for Rust servers using Hugging Face Inference Providers.

## Requirements

- **DeathNotes** plugin (required)
- **BetterChat** plugin (optional, for enhanced chat integration)
- Hugging Face account (free)

## Installation

1. Place `DeathFeedFree.cs` in your `oxide/plugins` folder
2. Reload the plugin: `oxide.reload DeathFeedFree`
3. Edit `oxide/config/DeathFeedFree.json` and add your API token
4. Reload again to apply the token

## Getting Your API Token

1. Create a free account at [huggingface.co](https://huggingface.co)
2. Go to [hf.co/settings/tokens](https://hf.co/settings/tokens)
3. Create a new token with **"Make calls to Inference Providers"** permission
4. Copy the token into your config

## Configuration

```json
{
  "Config Version": "1.0.0",
  "Enabled": true,
  "API Token (Hugging Face)": "hf_xxxxxxxxxxxxx",
  "Model": "meta-llama/Llama-3.3-70B-Instruct",
  "Provider (auto/fastest/cheapest/groq/together/cerebras)": "auto",
  "System Prompt": "You are a witty sports commentator...",
  "Max Tokens": 64,
  "Temperature": 0.8,
  "Cooldown Seconds": 5.0,
  "Response Prefix": "[Commentary]",
  "Response Color": "#FFD700",
  "Use BetterChat Integration": true,
  "Bot Name": "Death Feed",
  "Bot Steam ID (0 = server)": 0,
  "Chat Channel (0 = Global, 1 = Team)": 0,
  "Play Sound": false,
  "Sound Prefab": "assets/prefabs/misc/easter/painted eggs/effects/egg_upgrade.prefab",
  "Debug Mode": false
}
```

### Config Options

| Option | Default | Description |
|--------|---------|-------------|
| Enabled | `true` | Enable/disable the plugin |
| API Token | `""` | Your Hugging Face token |
| Model | `meta-llama/Llama-3.3-70B-Instruct` | AI model to use |
| Provider | `auto` | Provider selection (see below) |
| System Prompt | *see config* | Instructions for the AI commentator |
| Max Tokens | `64` | Maximum response length (1-256) |
| Temperature | `0.8` | Creativity (0.0-2.0, higher = more random) |
| Cooldown Seconds | `5` | Minimum seconds between comments |
| Response Prefix | `[Commentary]` | Text before each comment |
| Response Color | `#FFD700` | Chat message color (hex) |
| Use BetterChat Integration | `true` | Use chat.add command for better integration |
| Bot Name | `Death Feed` | Name shown in chat |
| Bot Steam ID | `0` | Steam ID for the bot (0 = server) |
| Chat Channel | `0` | 0 = Global, 1 = Team |
| Play Sound | `false` | Play sound when comment is posted |
| Debug Mode | `false` | Enable debug logging |

### Provider Selection

The provider determines which AI infrastructure runs your model:

| Value | Behavior |
|-------|----------|
| `auto` | Hugging Face chooses (with automatic failover) |
| `fastest` | Selects provider with highest throughput |
| `cheapest` | Selects provider with lowest cost |
| `groq` | Force Groq |
| `together` | Force Together AI |
| `cerebras` | Force Cerebras |
| `sambanova` | Force SambaNova |

Using `auto` is recommended as Hugging Face handles failover automatically.

## Commands

| Command | Description |
|---------|-------------|
| `deathfeed.status` | Show plugin status and config |
| `deathfeed.test` | Send a test death message to the API |

## How It Works

1. DeathNotes broadcasts a death message
2. DeathFeedFree intercepts via the `OnDeathNotice` hook
3. If cooldown has passed, sends the death message to Hugging Face
4. AI generates a witty commentary
5. Commentary is broadcast to all players in chat

## Customizing the AI

Edit the **System Prompt** to change the AI's personality:

**Sports Commentator (default):**
```
You are a witty sports commentator providing brief, entertaining commentary on deaths in a Rust game server. Keep responses to 1-2 sentences, be funny but not offensive. No slurs or excessive profanity.
```

**Dark Humor:**
```
You're a morbid comedian commenting on deaths in Rust. One sentence, dark humor, no slurs.
```

**Pirate:**
```
Arr! Ye be a pirate narrator for Rust deaths. Keep it to one sentence, matey!
```

## Free Tier Limits

Hugging Face's free tier has usage limits. To stay within limits:

- Keep `Max Tokens` low (64 is good)
- Set a reasonable `Cooldown Seconds` (5+ recommended)
- Use `auto` or `fastest` provider for best availability

If you get rate-limited (429 errors), increase the cooldown.

## Troubleshooting

**"DeathNotes not found"**
- Install the DeathNotes plugin

**"Auth failed"**
- Check your API token is correct
- Ensure the token has "Make calls to Inference Providers" permission

**No comments appearing**
- Enable `Debug Mode` to see what's happening
- Check the cooldown isn't too long
- Verify DeathNotes is broadcasting deaths

**Rate limited (429)**
- Increase `Cooldown Seconds`
- You've hit Hugging Face's free tier limit

## Credits

- **Author:** Goo_
- **Version:** 1.0.0
- **API:** [Hugging Face Inference Providers](https://huggingface.co/docs/inference-providers)
