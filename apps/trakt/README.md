# Trakt

Shows what you're watching on [Trakt](https://trakt.tv), or your most recently watched titles. Without a username or sign-in, it shows trending shows and movies.

Trakt needs every self-hosted server to use its own Trakt app, so you need a client ID either way. Creating a Trakt app requires a verified GitHub account.

## Public profile

1. Create an app in your [Trakt app settings](https://app.trakt.tv/settings/apps). Use `http://localhost` as the redirect URI. It isn't used.
2. In the Tronbyt app's settings, fill in **Trakt Client ID** and **Trakt Username**, then save.

## Private profile

Signing in requires **Tronbyt Server 2.7.0 or later**, opened over `https://` or at `localhost`. Trakt rejects other `http://` redirect URIs.

1. In the Tronbyt app's settings, click **Set up an OAuth client** under **Trakt**. The endpoints are already filled in:
   - **Authorization endpoint**: `https://auth.trakt.tv/oauth/authorize`
   - **Token endpoint**: `https://auth.trakt.tv/oauth/token`
2. Copy the **Redirect URI** from the form. Keep the tab open and don't reload it, because a reload changes the URI.
3. In another tab, create an app in your [Trakt app settings](https://app.trakt.tv/settings/apps) and paste in the redirect URI.
4. Copy the Trakt app's **Client ID** into the Tronbyt form and click **Save**. Leave **Client secret** empty if Trakt didn't give you one.
5. Back in the app's settings, paste the same client ID into **Trakt Client ID** and save.
6. Open the app's settings again and click **Sign in** under **Trakt**.

If you're signed in, the app uses that account and ignores **Trakt Username**.
