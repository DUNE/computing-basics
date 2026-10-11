---
title: Storage Spaces (2026)
teaching: 30
exercises: 15
questions:
- What are the types and roles of DUNE's data volumes? 
- What are the commands and tools to handle data?  
objectives:  
- Understanding the data volumes and their properties
- Displaying volume information (total size, available size, mount point, device location)
- Differentiating the commands to handle data between grid accessible and interactive volumes
keypoints:
- Home directories are centrally managed by Computing Division and meant to store setup scripts, do NOT store certificates here.
- Network attached storage (NAS) `/exp/dune/app` is primarily for code development.
- The NAS `/exp/dune/data` is for store ntuples and small datasets.
- dCache volumes (tape, resilient, scratch, persistent) offer large storage with various retention lifetime.
- The tool suites idfh and XRootD allow for accessing data with appropriate transfer method and in a scalable way.
---

{% include 02-storage-spaces.toc.md %}

<!--
## This is an updated version of the 2023 training

#### Live Notes

Participants are encouraged to monitor and utilize the [Livedoc for May. 2023](https://docs.google.com/document/d/19XMQqQ0YV2AtR5OdJJkXoDkuRLWv30BnHY9C5N92uYs/edit?usp=sharing) to ask questions and learn.  For reference, the [Livedoc from Jan. 2023](https://docs.google.com/document/d/1sgRQPQn1OCMEUHAk28bTPhZoySdT5NUSDnW07aL-iQU/edit?usp=sharing) is provided.

Temporary Note: This lesson (02-storage-spaces.md) was imported from the [Jan. 2023 lesson](https://github.com/DUNE/computing-training-basics-short/tree/gh-pages/_episodes) which was a shortened version of the training. The May 2022 training event was a two day event, see [02-storage-spaces.md (May 2022)](https://github.com/DUNE/computing-training-basics/blob/gh-pages/_episodes/02-storage-spaces.md) for reference. Quiz blocks were added.

-->

#### Workshop Video for Storage Spaces from September 2026

<!--
The session will be captured on video a placed here after the workshop for asynchronous study.
-->

<center>
<iframe width="560" height="315" src="https://www.youtube.com/embed/RrH4L_beS2c" title="04-DUNE_Computing_Unicamp_20260912-Data-Storage" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
</center>

<!--
04-DUNE_Computing_Unicamp_20260912-Data-Storage.mp4 https://youtu.be/RrH4L_beS2c 
-->

[Link to Full Unicamp 2026 Video Playlist](https://www.youtube.com/playlist?list=PLeEzdJBclJ6I)


<!--
### Workshop Storage Spaces Video from December 2024
-->

<!--
The session will be captured on video a placed here after the workshop for asynchronous study.
A similar session from May 2022 was captured for your asynchronous review.
-->

<!--
<center>
<iframe width="560" height="315" src="https://www.youtube.com/embed/5dX2BsgW05Y" title="DUNE Computing Tutorial Dec 2024 Storage Spaces" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
</center>
-->

Archive of an earlier version of this storage spaces training:  [DUNE Computing Tutorial Dec 2024 Storage Spaces](https://youtu.be/5dX2BsgW05Y)


## Introduction
There are five types of storage volumes that you will encounter at Fermilab (or CERN): 

- local hard drives
- network attached storage
- large-scale, distributed storage
- Rucio Storage Elements (RSE's) (a specific type of large-scale, distributed storage)
- CERN Virtual Machine File System (CVMFS)

Each has its own advantages and limitations, and knowing which one to use when isn't all straightforward or obvious. But with some amount of foresight, you can avoid some of the common pitfalls that have caught out other users.


## Vocabulary

**What is POSIX?** A volume with POSIX access (Portable Operating System Interface [Wikipedia](https://en.wikipedia.org/wiki/POSIX)) allow users to directly read, write and modify using standard commands, e.g. using bash scripts, fopen(). In general, volumes mounted directly into the operating system.

**What is meant by 'grid accessible'?** Volumes that are grid accessible require specific tool suites to handle data stored there. Grid access to a volume is NOT POSIX access. This will be explained in the following sections.

**What is immutable?** A file that is immutable means that once it is written to the volume it cannot be modified. It can only be read, moved, or deleted. This property is in general a restriction imposed by the storage volume on which the file is stored. Not a good choice for code or other files you want to change.  

## Interactive storage volumes - mounted on dunegpvmXX.fnal.gov or lxplus.cern.ch

### Your home area 
Your home area is similar to the user's local hard drive but network mounted
* access speed to the volume very high, on top of full POSIX access
* network volumes are NOT safe to store certificates and tickets
* important: users have a single home area at FNAL used for all experiments 
* not accessible from grid worker nodes
* not for code development (home area is 5 GB)

#### at Fermilab
* you need a valid Kerberos ticket in order to access files in your Home area
* periodic snapshots are taken so you can recover deleted files. (/nashome/.snapshot) 
* permissions are set so your collaborators cannot see files in your home area

#### at CERN
* CERN uses AFS for your home area
* [AFS info from CERN](https://twiki.cern.ch/twiki/bin/view/Main/HowtoUseLxplus)


> ## Note: your home area is small and private
> You want to use your home area for things that only you should see.  If you want to share files with collaborators you need to put them in the /app/ or /data/ areas described below. 
{: .callout}


<!-- FIXME - notes on caches for VNC/VScode PIP -->


### Locally mounted volumes
local volumes are physical disks, mounted directly on the computer
* physically inside the computer node you are remotely accessing
* mounted on the machine through the motherboard (not over network)
* used as temporary storage for infrastructure services (e.g. /var, /tmp,)
* can be used to store certificates and tickets. (These are saved there automatically with owner-read enabled and other permissions disabled.)
* usually very small and should not be used to store data files or for code development
* files on these volumes are not backed up

### Network Attached Storage (NAS) 
NAS elements behave similarly to a locally mounted volume.
* functions similar to services such as Dropbox or OneDrive
* fast and stable POSIX access to these volumes
* volumes available only on a limited number of computers or servers
* not available on grid computing (FermiGrid, Open Science Grid, WLCG, HPC, etc.)
#### At Fermilab
* /exp/dune/app/users/....<yourdir> has periodic snapshots in /exp/dune/app/....<yourdir>/.snap, but /exp/dune/data does NOT
* easy to share files with colleagues using /exp/dune/data and /exp/dune/app
* See the [Ceph](https://fifewiki.fnal.gov/wiki/Ceph) documentation for details on those systems.
#### At CERN
At CERN the analog is EOS
See [EOS](https://cern.service-now.com/service-portal?id=kb_article&n=KB0001998) for information about using EOS


### Grid-accessible storage volumes - dCache

The following areas are dCache volumes that are grid accessible via methods such as `xrdcp/xrootd` and `ifdh`. You can read files residing in dCache across DUNE if you have the appropriate authorization. Writing files may require special permissions.  

Whenever possible, these storage elements should be accessed via `ifdh` or `xrootd` rather than cp or scp (see next section) as the visible NFS mount points on interactive nodes are slow, unstable, and can cause the node to become unusable.

- At Fermilab, an instance of dCache+CTA is used for large-scale, distributed storage with capacity for more than 100 PB of storage and O(10000) connections. 
- At CERN, the analog is EOS+CTA

At Fermilab (CTA) and CERN (CTA), some files are backed up to tape and may not be immediately accessible.

DUNE also maintains disk copies of most recent files across many sites worldwide.

Here are the different dCache volumes:

#### Persistent dCache
 `/pnfs/dune/persistent/` is "persistent" storage. If a file is in persistent dCache, the data in the file is actively available for reads at any time and will not be removed until manually deleted by user.  The persistent dCache contains 3 logical areas: 
 
1.  `/pnfs/dune/persistent/users` in which every user has a quota up to 5TB total  
 
2.  `/pnfs/dune/persistent/physicsgroups`.  This is dedicated for DUNE Physics groups and managed by the respective physics conveners of those physics groups. 
 [Physics Groups Persistent Space](https://wiki.dunescience.org/wiki/DUNE_Computing/Using_the_Physics_Groups_Persistent_Space_at_Fermilab) gives more details on how to get 
 access to these groups.  In general, if you need to store more than 5TB in persistent dCache you should be working with the Physics Groups areas. 

3.  the "staging" area `/pnfs/dune/persistent/staging` which is not accessible by regular users but is by far the largest of the three.  It is used for official datasets.


#### Scratch dCache
`/pnfs/dune/scratch/` is a large volume shared across all experiments. When a new file is written to scratch space, old files are removed in order to make room for the newer file. Removal is based on Least Recently Utilized (LRU) policy, and performed by an automated daemon.
In DUNE the most common use of this volume is for writing output from grid batch jobs.

#### Tape-backed dCache
Tape-backed disk based storage areas that have their contents mirrored to permanent storage on CTA tape.  

Files are not available for immediate read on disk, but needs to be 'staged' from tape first ([see video of a tape storage robot](https://www.youtube.com/watch?v=kiNWOhl00Ao)).

<!-- **Resilient dCache**: NOTE: DIRECT USAGE is being phased out and if the Rapid Code Distribution function in POMS/jobsub does not work for you, consult with the FIFE team for a solution (handles custom user code for their grid jobs, often in the form of a tarball. Inappropriate to store any other files here (NO DATA OR NTUPLES)). -->

#### Rucio Storage Elements
 Rucio Storage Elements (or RSEs) are storage elements provided by collaborating institutions for official DUNE datasets.  Data stored in DUNE RSE's must be fully cataloged in the [metacat][metacat] catalog and is managed by the DUNE data management team. This is where you find the official data samples.

 See the [data management]({{ site.baseurl }}/03-data-management) lesson for much more information about using the `rucio` system to find official data.

> ## Reminder - When reading from dcache always use the xroot root: syntax, not direct /pnfs
> The Fermilab dcache areas have NFS mounts.  These are for your convenience, they allow you to look at the directory structure and, for example, remove files.  However, NFS access is slow, inconsistent, and can hang the machine if I/O heavy processes use it.  Always use the `xroot root://<site>` ... when reading/accessing files instead of `/pnfs/` directly.  Once you have your dune environment set up the `pnfs2xrootd` command can do the conversion to `root:` format for you (only for files at FNAL for now). 
{: .callout} 

### CVMFS
CVMFS is the  CERN Virtual Machine File System is a centrally managed storage area that is distributed over the network, and utilized to distribute common software and a limited set of reference files. CVMFS is mounted over the network, and can be utilized on grid nodes, interactive nodes, and personal desktops/laptops. It is read only, and the most common source for centrally maintained versions of experiment software libraries/executables. CVMFS is mounted at `/cvmfs/` and access is POSIX-like, but read only.  

See [CVMFS]({{ site.baseurl }}/02.3-cvmfs) for more information.

> ## Side note: What is my quota?
> 
> We use multiple systems so there are multiple ways for checking your disk quota.
> 
> > ## Your home area at FNAL
> > 
> > ~~~
> > quota -u -m -s
> > ~~~
> > {: ..language-bash}
> {: .solution}
> > ## Your home area at CERN
> > ~~~
> > fs listquota
> > ~~~
> > {: ..language-bash}
> {: .solution}
> > ## The /app/ and /data/ areas at FNAL
> > 
> > These use the Ceph file system which has directory quotas instead of user quotas.
> > See the quota section of:
> > [https://fifewiki.fnal.gov/wiki/Ceph#Quotas](https://fifewiki.fnal.gov/wiki/Ceph#Quotas)
> > 
> > The most useful commands for general users are
> > ~~~
> > getfattr -n ceph.quota.max_bytes /exp/dune/app/users/$USER
> > getfattr -n ceph.quota.max_bytes /exp/dune/data/users/$USER
> > ~~~
> > {: ..language-bash}
> {: .solution} 
> > ## EOS at CERN
> > 
> > ~~~
> > export EOS_MGM_URL=root://eosuser.cern.ch
> > eos quota
> > ~~~
> > {: ..language-bash}
> {: .solution}
> > ## Fermilab dCache
> > 
> > To see your persistent usage visit [here](https://fifemon.fnal.gov/monitor/d/000000175/dcache-persistent-usage-by-vo?orgId=1&var-VO=dune) (bottom left) or
> > go to [https://fndca.fnal.gov/cgi-bin/quota.py](https://fndca.fnal.gov/cgi-bin/quota.py) - you need to be on the Fermilab VPN - otherwise it sits there not loading. 
> > 
> {: .solution}
{: .challenge}



## Summary on storage spaces
Full documentation: [Understanding Storage Volumes](https://cdcvs.fnal.gov/redmine/projects/fife/wiki/Understanding_storage_volumes)

|-------------+------------------+----------+-------------+----------------+------------+--------------+-----------|
|    | Quota/Space | Retention Policy | Tape Backed? | Retention Lifetime on disk |	Use for	| Path | Grid Accessible |
|-------------+------------------+----------+-------------+----------------+------------+--------------+-----------|
| Home Area (NFS mount)	| Yes (~10 GB) | Centrally Managed by ITD | No | Until manually deleted | Storing global environment scripts (All FNAL Exp) | /nashome/\<letter\>/\<uid\>| No |
|-------------+------------------+----------+-------------+----------------+------------+--------------+-----------|
| NAS Data | Yes (~1 TB)/ 62 TB total | Managed by Experiment | No | Until manually deleted | Storing final analysis samples | /exp/dune/data | No |
|-------------+------------------+----------+-------------+----------------+------------+--------------+-----------|
| NAS App | Yes (~100 GB)/ ~50 TB total | Managed by Experiment | No | Until manually deleted | Storing and compiling software | /exp/dune/app | No |
|-------------+------------------+----------+-------------+----------------+------------+--------------+-----------|
| Persistent dCache	| Yes(5)/~400 TB/exp | Managed by User/Exp| No| Until manually deleted | immutable files w/ long lifetime	| /pnfs/dune/persistent/users	| Yes |
|-------------+------------------+----------+-------------+----------------+------------+--------------+-----------|
| Persistent PhysGrp	| Yes(50)/~500 TB/exp | Managed by PhysGrp| No| Until manually deleted | immutable files w/ long lifetime	| /pnfs/dune/persistent/physicsgroups	| Yes |
|-------------+------------------+----------+-------------+----------------+------------+--------------+-----------|
| Scratch dCache | No/no limit | LRU eviction - least recently used file deleted | No | Varies, ~30 days (*NOT* guaranteed) | immutable files w/ short lifetime | /pnfs/dune/scratch	| Yes |
|-------------+------------------+----------+-------------+----------------+------------+--------------+-----------|
| Tape backed| dCache	No/O(40) PB | LRU eviction (from disk) | Yes | Approx 30 days | Long-term archive | /pnfs/dune/... | Yes |
|-------------+------------------+----------+-------------+----------------+------------+--------------+-----------|
| Rucio	| 25 PB | Centrally Managed by DUNE  | Yes | Each file has retention policy | Official DUNE Data samples | use rucio/justIN to access| Yes |
|-------------+------------------+----------+-------------+----------------+------------+--------------+-----------|


![Storage Picture](../fig/Storage2026.png){: .image-with-shadow }

## Monitoring and Usage
Remember that these volumes are not infinite, and monitoring your and the experiment's usage of these volumes is important to smooth access to data and simulation samples. To see your persistent usage visit [here](https://fifemon.fnal.gov/monitor/d/000000175/dcache-persistent-usage-by-vo?orgId=1&var-VO=dune) (bottom left):

And to see the total volume usage at Rucio Storage Elements around the world:


<!-- FIXME - make a table of how to check quotas -->

**Resource** [DUNE Rucio Storage](https://dune-os.monitoring.edi.scotgrid.ac.uk/app/dashboards#/view/70a0baa0-8a3b-11ef-9dc8-5d2d451cf204?_g=(filters:!(),refreshInterval:(pause:!t,value:0),time:(from:now-1d,to:now))&_a=(description:'',filters:!(),fullScreenMode:!f,options:(hidePanelTitles:!f,useMargins:!t),query:(language:kuery,query:''),timeRestore:!t,title:'Rucio%20Overview',viewMode:view))


> ## Note - do not blindly copy files from personal machines to DUNE systems.
> You may have files on your personal machine that contain personal information, licensed software or (god forbid) malware or pornography.  Do not transfer any files from your personal machine to DUNE machines unless they are directly related to work on DUNE.  You must be fully aware of any file's contents. We have seen it all and we do not want to. 
{: .callout} 

### The df command

To find out what types of volumes are available on a node can be achieved with the command `df`. The `-h` is for _human readable format_. It will list a lot of information about each volume (total size, available size, mount point, device location).
~~~
df -h
~~~
{: .language-bash}

> ## Exercise 1
> From the output of the `df -h` command, identify:
> 1. the home area
> 2. the NAS storage spaces
> 3. the different dCache volumes
{: .challenge}


## Global data access tools

This section will teach you the main tools and commands to display storage information and access data.

### authentication for dCache

Fast access to data in dCache volumes requires authentication. See [Tokens]({{ site.baseurl }}/Tokens) for instruction on authenticating via tokens.

> ## Exercise 2
> * use the instructions at [Tokens]({{ site.baseurl }}/Tokens) to get a token
> * issue the command:
> ~~~
> httokendecode
> ~~~
> {: .language-bash}
> to check that you have a token
{: .challenge}

### ifdh 

 `ifdh` stands for Intensity Frontier Data Handling. It is a Fermilab specific tool suite that facilitates selecting the appropriate data transfer method from many possibilities while protecting shared resources from overload. You may see *ifdhc*, where *c* refers to *client*.

 `ifdh` is useful if you want to make directories and write files at Fermilab. If you just want to read files, the `xroot` system (described below) works globally.

<!-- > ## Note
>  `ifdh` is much more efficient than NFS file access.  Please use it and/or `xrdcp/xrootd` when accessing remote files. 
{: .challenge} -->

### example of an ifdh copy

Here is an example of copying a file. Refer to the [Mission Setup]({{ site.baseurl }}/setup.html) for  the setups. 



Do the standard [al9 setup]({{ site.baseurl }}/al9_setup) 


once you are set up 
~~~
export IFDH_TOKEN_ENABLE=1 # only need to do this once
ifdh cp root://fndcadoor.fnal.gov:1094/pnfs/fnal.gov/usr/dune/tape_backed/dunepro/physics/full-reconstructed/2023/mc/out1/MC_Winter2023_RITM1592444_reReco/54/05/35/65/NNBarAtm_hA_BR_dune10kt_1x2x6_54053565_607_20220331T192335Z_gen_g4_detsim_reco_65751406_0_20230125T150414Z_reReco.root /dev/null
~~~
{: .language-bash}

This should go quickly as you are not actually writing the file. 

<!-- FIXME - make certain we have a valid file -->

Note, if the destination for an `ifdh cp` command is a directory instead of filename with full path, you have to add the "-D" option to the command line.

Prior to attempting the first exercise, please take a look at the full list of IFDH commands, to be able to complete the exercise. In particular, `cp`, `rmdir`,

**Resource:** [ifdh commands](https://github.com/fnal-fife/ifdhc/wiki/Ifdh-commands)


> ## Exercise 3
> use normal `mkdir` to create a directory in your dCache scratch area (/pnfs/dune/scratch/users/${USER}/) called "DUNE_tutorial_2026" 
> Using the `ifdh command, complete the following tasks:
> * copy /exp/dune/app/users/${USER}/my_first_login.txt file to that directory
> * copy the my_first_login.txt file from your dCache scratch directory (i.e. DUNE_tutorial_2026) to /dev/null
> * remove the directory DUNE_tutorial_2026
> * create the directory DUNE_tutorial_2026_data_file
> Note, if the destination for an ifdh cp command is a directory instead of filename with full path, you have to add the "-D" option to the command line. Also, for a directory to be deleted, it must be empty.
> 
> Note `ifdh` no longer has a `mkdir` command as it auto-creates directories.  In this example, we use the NFS command `mkdir` directly for clarity. 
> 
> > ## Answer
> > ~~~
> > mkdir /pnfs/dune/scratch/users/${USER}/DUNE_tutorial_2026
> > ifdh cp -D /exp/dune/app/users/${USER}/my_first_login.txt /pnfs/dune/scratch/users/${USER}/DUNE_tutorial_2026
> > ifdh cp /pnfs/dune/scratch/users/${USER}/DUNE_tutorial_2026/my_first_login.txt /dev/null
> > ifdh rm /pnfs/dune/scratch/users/${USER}/DUNE_tutorial_2026/my_first_login.txt
> > ifdh rmdir /pnfs/dune/scratch/users/${USER}/DUNE_tutorial_2026
> > mkdir /pnfs/dune/scratch/users/${USER}/DUNE_tutorial_2026_data_file
> > ~~~
> > {: .language-bash}
> {: .solution}
{: .challenge}

### xrootd 
The eXtended ROOT daemon (xrootd) is a software framework designed for accessing data from various architectures in a complete scalable way (in size and performance). 

XRootD is most suitable for read-only data access.
[XRootD Man pages](https://xrootd.slac.stanford.edu/docs.html)

#### xrootd or ifdh?

`ifdh` is Fermilab specific while `xrootd` can access any DUNE dCache server.

`ifdh` handles some of the server details internally while `xrootd` expects special XRoot Uniform Identifies (URI's) that include the server info.  


#### a test

Issue the following command. Please look at the input and output of the command, and recognize that this is a listing of /pnfs/dune/scratch/users/${USER}/DUNE_tutorial_2026 Try and understand how the translation between a NFS path and an xrootd URI could be done by hand if you needed to do so.

~~~
xrdfs root://fndcadoor.fnal.gov:1094/ ls /pnfs/fnal.gov/usr/dune/scratch/users/${USER}/
~~~
{: .language-bash}

Note that you use the xrootd_urls to stream remote data. 

It can be implemented in standalone C++ as

~~~
TFile * thefile = TFile::Open(<xrootd_uri>)
~~~
{: .language-c++}

or PyROOT code as

~~~
thefile = ROOT.TFile.Open(<xrootd_uri>)
~~~
{: .language-python}

You can even use it with larsoft

~~~
lar -c my.fcl <xrootd_uri>
~~~
{: .language-bash}

### What is the right xroot path - URI - for a file?

#### Use metacat/rucio to find a file replica

(This is the next [episode]({{ site.baseurl }}/03-data-management)). It describes tools to find files globally that return the URI. 

#### if file is in /pnfs/ you can directly convert its path to a URI

If a file is in `/pnfs/dune/tape_backed/dunepro/protodune-sp/reco-recalibrated/2021/detector/physics/PDSPProd4/00/00/51/41/\'
'np04_raw_run005141_0003_dl9_reco1_18127219_0_20210318T104440Z_reco2_51835174_0_20211231T143346Z.root`

the command 

~~~
pnfs2xrootd /pnfs/dune/tape_backed/dunepro/protodune-sp/reco-recalibrated/2021/detector/physics/PDSPProd4/00/00/51/41/np04_raw_run005141_0003_dl9_reco1_18127219_0_20210318T104440Z_reco2_51835174_0_20211231T143346Z.root
~~~
{: .language-bash}


will return the correct xrootd URI: 

~~~
root://fndcadoor.fnal.gov:1094//pnfs/fnal.gov/usr/dune/tape_backed/dunepro/protodune-sp/reco-recalibrated/2021/detector/physics/PDSPProd4/00/00/51/41/np04_raw_run005141_0003_dl9_reco1_18127219_0_20210318T104440Z_reco2_51835174_0_20211231T143346Z.root
~~~
{: .output}

> ## Note - if you don't have pnfs2xrootd on your system 
> pnfs2xrootd is not native in al9 yet so you need to copy it over.
> Copy [this file]({{ site.baseurl}}/pnfs2xrootd) to your local area, make it executable and use it instead.
{: .callout}

you can then 

~~~ 
root -l <that long root: path>
~~~ 
{: .language-bash}

to open the root file.  

This even works if the file is in Europe - which you cannot do with a direct /pnfs! (NOTE! when using tokens, if root:// doesn't work, try roots:// this doesn't work with the root command yet but it will shortly.)

~~~
#Need to setup root executable in the environment first...
    # SL7commented out
    #export DUNELAR_VERSION=v10_22_00d01
    #export DUNELAR_QUALIFIER=e26:prof
    #export UPS_OVERRIDE="-H Linux64bit+3.10-2.17"
    #source /cvmfs/dune.opensciencegrid.org/products/dune/setup_dune.sh
    #setup dunesw $DUNELAR_VERSION -q $DUNELAR_QUALIFIER
    #setup justin # use justin to get appropriate tokens

# now do AL9

. /cvmfs/dune.opensciencegrid.org/spack/setup-env.sh
spack env activate dune-prototype
justin time  # this will ask you to authenticate via web browser
justin get-token # this actually gets you a token
~~~
{: .language-bash}

~~~
{% include examplerootfile.md %}
~~~
{: .language-bash}

<!-- FIXME update the root version  -->

See the next episode on [data management]({{ site.baseurl }}/03-data-management) for instructions on finding files worldwide. 

> ## Note Files in /tape_backed/ may not be immediately accessible, those in /persistent/ and /scratch/ are. 
{: .callout}
  
> ## Is my file available or stuck on tape?
> files in /tape_backed/ storage at Fermilab are migrated to tape and may not be on disk?
> You can check this by doing the following **in an AL9 window**
> ~~~
> gfal-xattr  <xrootpath> user.status
> ~~~
> {: .language-bash}
> if it is on disk you get
> ~~~
> ONLINE
> ~~~
> {: .output}
> if it is only on tape you get
> ~~~
> NEARLINE 
> ~~~
> {: .output}
> or 'UNKNOWN'
>  (This command doesn't always work on SL7 so use an AL9 window)
{: .challenge}



## Quiz

> ## Question 01
>
> Which volumes are directly accessible (POSIX) from grid worker nodes?
> <ol type="A">
> <li>/exp/dune/data</li>
> <li>DUNE CVMFS repository</li>
> <li>/pnfs/dune/scratch</li>
> <li>/pnfs/dune/persistent</li>
> <li>None of the Above</li>
> </ol>
>
> > ## Answer
> > The correct answer is B - DUNE CVMFS repository.
> > {: .output}
> {: .solution}
{: .challenge}

> ## Question 02
>
> Which data volume is the best location for the output of an analysis-user grid job?
> <ol type="A">
> <li>dCache scratch (/pnfs/dune/scratch/users/${USER}/)</li>
> <li>dCache persistent (/pnfs/dune/persistent/users/${USER}/)</li>
> <li>CTA tape (/pnfs/dune/tape_backed/users/${USER}/)</li>
> <li>user’s home area (`~${USER}`)</li>
> <li>CEPH data volume (/exp/dune/data or /exp/dune/app)</li>
> </ol>
>
> > ## Answer
> > The correct answer is A, dCache scratch (/pnfs/dune/scratch/users/${USER}/).
> > {: .output}
> {: .solution}
{: .challenge}

> ## Question 03
>
> You have written a shell script that sets up your environment for both DUNE and another FNAL experiment. Where should you put it?
> <ol type="A">
> <li>DUNE CVMFS repository</li>
> <li>/pnfs/dune/scratch/</li>
> <li>/exp/dune/app/</li>
> <li>Your GPVM home area</li>
> <li>Your laptop home area</li>
> </ol>
>
> > ## Answer
> > The correct answer is D - Your GPVM home area.
> > {: .output}
> {: .solution}
{: .challenge}

> ## Question 04
>
> What is the preferred way of reading a file interactively?
> <ol type="A">
> <li>Read it across the nfs mount on the GPVM</li>
> <li>Download the whole file to /tmp with xrdcp</li>
> <li>Open it for streaming via xrootd</li>
> <li>None of the above</li>
> </ol>
>
> > ## Answer
> > The correct answer is C - Open it for streaming via xrootd. Use `pnfs2xrootd`  or `metacat/rucio` to generate the streaming path. 
> > {: .output}
> > Comment here
> {: .solution}
{: .challenge}

## Useful links to bookmark

* [ifdh commands (redmine)](https://github.com/fnal-fife/ifdhc/wiki/Ifdh-commands)
* [Understanding storage volumes (redmine)](https://github.com/fnal-fife/ifdhc/wiki/Ifdh-commands)
<!-- * How DUNE storage works: [pdf](https://dune-data.fnal.gov/tutorial/howitworks.pdf) -->

---

{%include links.md%} 
