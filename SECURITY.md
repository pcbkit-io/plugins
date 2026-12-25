# Security

Found a way to read or change what is not yours in PCBKit, or a fault in these plugins that could
harm someone who installs them? Write to <support@pcbkit.io> with "Security" in the subject: what
you did, what happened and what you expected. Please do not open a public issue for it, and do not
read, change or keep other people's data while looking.

The plugins themselves run no code on your computer: they hold a skill (text) and the address of
PCBKit's server, `https://mcp.pcbkit.io/mcp`, which your agent signs in to by OAuth. They hold no
key or token. Only the latest version on `main` is maintained.
