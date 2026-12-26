# Trakt

Shows what you're watching on [Trakt](https://trakt.tv), or your most recently watched titles. Until you sign in, it shows trending shows and movies.

Requires **Tronbyt Server 2.7.0 or later**.

## Setup

Trakt needs every self-hosted server to use its own Trakt app.

1. Add Trakt to a device and open its settings. Under **Trakt**, click **Set up an OAuth client**. The endpoints are already filled in:
   - **Authorization endpoint**: `https://auth.trakt.tv/oauth/authorize`
   - **Token endpoint**: `https://auth.trakt.tv/oauth/token`
2. Copy the **Redirect URI** from the form. Keep the tab open and don't reload it, because a reload changes the URI.
3. In another tab, create an app in your [Trakt app settings](https://app.trakt.tv/settings/apps) and paste in the redirect URI. Trakt may warn you if it doesn't start with `https://`.
4. Copy the Trakt app's **Client ID** into the Tronbyt form and click **Save**. Leave **Client secret** empty if Trakt didn't give you one.
5. Back in the app's settings, paste the same client ID into **Trakt Client ID** and save. Trakt requires it on every request, and Tronbyt only passes the sign-in token to the app.
6. Open the app's settings again and click **Sign in** under **Trakt**.

If the sign-in fails, check that you opened Tronbyt at the same address as the redirect URI.
