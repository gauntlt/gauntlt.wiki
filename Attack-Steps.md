Gauntlt provides attack steps for to use for working with Gauntlt.  These steps are available to use right out of the box with Gauntlt and let you use aliases for accessing some of the most used type of attacks.  

## A quick example
Take this following gauntlt attack step

`
When I run a "nmap-fast" attack
`

When gauntlt encounters the statement it knows to look up `nmap-fast` and change that to `nmap -F <host>` at runtime.  As long as you set a value for the host variable in your profile, this will execute.  This works because we have prepackaged some of the most common ways to use the attack tools with these short aliases.

## Attack Aliases 
Attack aliases like the above example of `nmap-fast` can be found in lib/gauntlt/attack_steps/*.json.  We plan on adding a way for you to have your own custom aliases load alongside our defaults.