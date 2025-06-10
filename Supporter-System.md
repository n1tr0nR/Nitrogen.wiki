## Supporter System

---
> This feature only works on the 1.21.5 version currently!

So you want to add a custom supporter system to your mod?
First, you need to make a custom class. I would recommend calling it something like `MODIDSupporterSystem`, but that is up to you.

Your class should extent `SupporterUtils`, and have all the necessary methods imported.

<details>
<summary>Full Class</summary>
This is how the class should look in the end:

***

```JAVA
public class MODIDSupporterSystem extends SupporterUtils {
    @Override
    protected String getId() {
        return MODID;
    }

    @Override
    protected URL getURL() throws MalformedURLException {
        return new URL(YOUR URL);
    }

    @Override
    protected boolean requiredSupporter() {
        return false;
    }
}
```

***

You should change MODID to your mod id, and the URL to be the URL you are targeting.

</details>

Where should the URL lead? 
Anywhere you are storing the raw data for the supporters. There is a format it uses, and it **NEEDS** to be correct.
Check out [Nitron Data](https://github.com/n1tr0nR/Data) for a base!

The link, should look something like this:
`"https://raw.githubusercontent.com/n1tr0nR/Data/main/players.json"` but you will change it to whatever your link is.
Feel free to follow [the link](https://raw.githubusercontent.com/n1tr0nR/Data/main/players.json) if you want to see how the raw data looks!

The only issue with this system, is that you have to update it yourself when people support. 

## Registering the SupporterUtil

Head to your `ModInitializer` class.
You should replace what I named mine, with what you named yours:

```JAVA
public static MODIDSupporterSystem util = new MODIDSupporterSystem();
```

Then in your `onInitialize`:
```JAVA
@Override
public void onInitialize() {
	new Thread(util::fetchPlayers).start();
}
```

## Locked To Supporters

If you want to lock the mod to only your supporters, add this to your `ClientModInitializer`:

```JAVA
@Override
public void onInitializeClient() {
    ClientTickEvents.END_CLIENT_TICK.register(client -> {
        if (client.player != null && Nitrogen.util.requiredSupporter() && Nitrogen.util.isPlayerSupporter(client.player)){
            throw new RuntimeException("MESSAGE");
        }
    });
}
```

You can change `MESSAGE` to be anything you want, as its what shows up in the crash log.

## How to check if a player is a supporter?

Well, its really easy! All you have to do is call a single method.
For me, its `Nitrogen.util.isPlayerSupporter(player)`. The `player` is a PlayerEntity.

## Final notes
This system refreshes itself every 5 minutes to avoid mass amounts of lag.

I will try to find a way to make the supporter system automatic, without requiring you to add the player name and UUID to the list.