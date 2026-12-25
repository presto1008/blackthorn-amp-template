# BLACKTHORN template for CubeCoders AMP

Runs the private BLACKTHORN co-op server in AMP. This repo holds only the template: no game files and no keys.

## What you need

| | |
|---|---|
| AMP | 2.6 or newer, on Linux x86_64 with Docker |
| Memory | 6 GB free for the server. It uses about 0.8 GB in the lobby and 4.1 GB in a match |
| Processor | About 0.5 to 0.7 of one core with two players |
| Disk | 12 GB free while installing, 5 GB afterwards |
| Port | **UDP 7777**, and no other. You can change it in AMP |
| Token | A GitHub token from the owner of the game. It can only read the server downloads |

## Set it up

1. In AMP, open **Configuration, Instance Deployment, Configuration Repositories** and add `presto1008/blackthorn-amp-template:main`. Press **Fetch**.
2. Create an instance of **Blackthorn: The Last Floor**.
3. Open the instance, then **Configuration, Blackthorn**. Fill in:
   - **GitHub Token**: the token
   - **Password**: what players type to get in
4. Press **Update**. It downloads about 4.5 GB and checks it.
5. Press **Start**. The first start takes a minute longer. It is ready when the console says `SERVER READY`.
6. Forward UDP 7777 on the router to this machine.

Players choose **Join co-op** in the game, type the address (an IP or a name, with `:port` if it is not 7777) and then the password.

## Update and roll back

- **Update:** leave **Server Version** empty and press **Update**. Empty means the latest finished version.
- **Test version:** type its name, such as `v0.1.0`. Test versions are never picked by themselves.
- **Roll back:** type the older version, press **Update**, then **Start**.

Players need the same version as the server. If not, the game tells them both versions.
If an update fails, the installed version stays as it was, and the console says why. Settings and logs are in the `data` folder, which updates never touch.

## Problems

| The console says | What to do |
|---|---|
| GitHub does not accept the token | The token is wrong or has expired. Get a new one |
| there is no version ... | Check the spelling of **Server Version** |
| the download is damaged | Press **Update** again |
| UDP port ... is already in use | Another program uses it. Choose another port |
