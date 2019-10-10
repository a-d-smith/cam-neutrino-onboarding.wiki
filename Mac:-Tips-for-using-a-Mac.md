## Macports

macports is a useful package manager for installing software. See [here](https://guide.macports.org/#installing) to install it. Once you have it installed you can use the `port` command to install useful things.

### Example: Installing root using macports
```bash
# To install root6 using macports
sudo port install root6

# If everything works, this should install root under `/opt/local/libexec/root6/`
# To tell your computer to where root lives, add the following lines to the file `~/.bash_profile`
vim ~/.bash_profile

# Add these lines:
export ROOTSYS=/opt/local/libexec/root6/
export ROOT_DIR=$ROOTSYS/share/root/cmake/
source $ROOTSYS/bin/thisroot.sh

# Now source your bash profile to run these lines (they will also run every time you open a terminal)
source ~/.bash_profile

# Finger's crossed... you should now be able to open root
root -l
```