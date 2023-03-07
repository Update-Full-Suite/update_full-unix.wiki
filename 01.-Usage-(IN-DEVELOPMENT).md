# Use Case

As the name states, the objective of this program is to conveniently and completely update almost any UNIX system. It does so by searching for a wide variety of package managers a system may have, including native and additional ones, and updating them based on the specifications provided by the end-user (Technical details found in its namesake page). Additionally, there is a sibling repository ([https://github.com/mportizlunyov/uf-CHECKSUM_STORAGE](https://github.com/mportizlunyov/uf-CHECKSUM_STORAGE)) which contains the checksums of the latest version (_1.1.0, March 06th 2023_) of the update script.

One good use case for this script could be to automatically update newly-installed UNIX systems, especially for personal devices for virtual machines.

**IMPORTANT NOTE: As of the latest version of the script (_1.1.0, March 06th 2023_), the program updates absolutely all programs from the package managers, and there is no feature to select packages to hold back.
Please understand your use cases, and advance appropriately.**


# Arguments available (IN DEVELOPMENT)

By default, the script performs a ping test, updates all package managers, including native and alternative, answers "Yes" to all prompts, and does so without making a log.

The default actions are not appropriate under all conditions, and there exists different types of arguments for the script to attempt to accommodate those needs as much as possible.

There are two types of arguments:
* **Functional**
* **Descriptive**

## Functional Arguments (IN DEVELOPMENT)

Functional Arguments are the types of arguments that ...