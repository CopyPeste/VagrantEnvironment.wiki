##### _This wiki aims to help CopyPeste developers and third-part contributors to use the provided testing environment._
  
  

***

**Required:**
* _Vagrant_
* _Virtual Box_
* _A VERY GOOD bandwidth speed (if it's not your case, it's fine. But I advise you to get a massive amount of tea/coffee/redbull/whatever-is-your-dope ready, because it might last longer than expected...)_

***

# \<TL;DR\>
#####Very first use:
Run setup_env.sh. During its execution it may prompt you to enter your root password : DO NOT WORRY :) The VM is configured to have a synced folder using NFS protocol instead of Rsync, that is the reason why it may ask you for a password.
#####And then?:
You can now use the virtual machine, run it from CLI with vagrant or directly from virtualbox. Vagrant command and options are quite easy to use and remember. Just run "vagrant" or "vagrant --help" to get hints (Vagrant is VERY talkative).  
# \</TL;DR\>

***
## Summary:
1. Vagrant
  1. What's Vagrant?
  2. Quick HowTo
  3. Memento
2. Virtual Box
  1. What's Virtual Box?
  2. Quick HowTo
  3. Memento
3. CopyPeste's specific needs
  1. Hardware
  2. Software
4. TroobleShoot
  1. Host related issues
  2. Guest related issues
  3. Undetermined
