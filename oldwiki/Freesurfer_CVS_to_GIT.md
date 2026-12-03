#acl LcnGroup:read,write,delete,revert All:

= CVS to git transition =

This page is meant to provide documentation which describes the transition of the freesurfer CVS source code repository into a git repository. The goal of this task is to accomplish the following 3 things:

 1. Convert the existing CVS repository into a git repository.
 2. Remove data files from the repository.
 3. Use 'git annex' to store the data files which were removed in the previous step.

== 1. CVS to git ==

To perform a direct transition of the freesurfer CVS source code repository into a git repository, [[ftp://surfer.nmr.mgh.harvard.edu/pub/dist/freesurfer/freesurfer_cvs/freesurfer_cvs.tar.gz|download the tarball]] which contains the CVSROOT directory and the authors-file.txt. Untar, set the CVSROOT environment variable, and run the following command:

{{{
$> /usr/bin/git cvsimport -p -x -C git_cvs_freesurfer -vA $CVSROOT/authors-file.txt -d $CVSROOT dev

or

$> /usr/bin/git cvsimport -C dev.git -d $CVSROOT -k -A $CVSROOT/authors-file.txt -v dev
...
}}}

== 2. Remove the data files ==

Using a combination of {{{git verify-pack}}} and {{{git rev-list}}} reveals the major violators in terms of data files are of the following extensions (*.bin, *.doc. *.gca, *.gcs, *.gif, *.gwt, *.gwv, *.img, *.mgh, *.mgz, *.pdf, *.png, *.ppt, *.reg, *.gz, *.tif *.wnk). Below we make a list of all files in the repo with these extensions which will be used later when re-adding them with to the git annex. Then we delete all those filetypes from the repository:

{{{
$> cd dev.git
$> find ./ -name '*.bin' -o -name '*.gca' -o -name '*.gcs' -o -name '*.gif' \
   -o -name '*.gwt' -o -name '*.gwv' -o -name '*.img' -o -name '*.mgh' \
   -o -name '*.mgz' -o -name '*.pdf' -o -name '*.png' -o -name '*.ppt' \
   -o -name '*.reg' -o -name '*.gz'  -o -name '*.tif' -o -name '*glnxa64' > ../git_annex_files.txt
$> git filter-branch -d /tmp/scratch --index-filter 'git rm --cached -f --ignore-unmatch \
   *.bin *.gca *.gcs *.gif *.gwt *.gwv *.img *.mgh *.mgz *.pdf *.png *.ppt *.reg *.gz *.tif' \
   --tag-name-filter cat -- --all
}}}

The {{{git filter-branch}}} manpage has a checklist for shrinking a repository
that recommends running {{{filter-branch}}} and then cloning to leave behind the cruft.

{{{
$> cd ~
$> git clone file://///home/zkaufman/git_cvs_freesurfer git_freesurfer_clone
}}}

A few online suggestions to further reduce bloat:

{{{
$> cd ~/git_freesurfer_clone
$> git reflog expire --verbose --expire=0 --all
$> git gc --prune=0
}}}

After these final steps the git repository went from 11Gigs to 527Megs!

== 3. Storing the data files with git annex ==

Before we add the files to git annex we need to do some initialization:

{{{
$> cd ~/git_freesurfer_clone
$> git annex init sand
}}}

Use the commands to add data files to the git annex:

{{{
#!/bin/bash
# git_annex.sh

CVS_DIR=/space/sand/1/users/zkaufman/git_filter_branch/trunk/dev
GIT_DIR=/space/sand/1/users/zkaufman/git_filter_branch/git/dev.git
GIT_ANNEX_FILELIST=${GIT_DIR}/../git_annex_files.txt

cd $GIT_DIR
for data_file in $(cat $GIT_ANNEX_FILELIST); do
  
  # Make sure file currently exists
  if [ ! -e $CVS_DIR/$data_file ]; then
    echo "$CVS_DIR/$data_file does not exist."
    continue
  fi

  # Make sure directory exists
  if [ ! -e $(dirname $data_file) ]; then
    cmd="mkdir $(dirname $data_file)"
    echo "${cmd}"
    $cmd
  fi
  
  cmd="cp $CVS_DIR/$data_file $GIT_DIR/$data_file"
  echo "${cmd}"
  $cmd
  cmd="git annex add $data_file"
  echo "${cmd}"
  $cmd
done

git commit -am "Initial add of data file into git annex."
}}}

Do again with stable branch. We now have a freesurfer git repository with data files being stored in git annex.

== 4. Addendum ==

We now create a "centralized" repository on the local file system for others to clone:

{{{
$> mkdir -p ~/freesurfer_git_repo/dev.git
$> cd ~/freesurfer_got_repo/dev.git
$> git init --bare
$> git annex init origin
}}}

Now push all changes from our clone to the "centralized" repository:

{{{
$> cd ~/git_freesurfer_clone
$> git remote rm origin
$> git remote add origin file://local_mount/space/sand/1/users/zkaufman/freesurfer_git_repo/dev.git
$> git push origin master
$> git annex copy --to origin
}}}

Developers clone the repository as follows:
{{{
$> git clone file://local_mount/space/sand/1/users/zkaufman/freesurfer_git_repo/dev.git
}}}

Cloning the repository will result in broken symlinks for all data files. However, these data files are not required for the build process and should not be needed by the developer. If the need should arise where a developer needs these a file stored in git annex, use the following command:
{{{
$> git annex get <path_to_file>    # Use "git annex get ." to retrieve all files
}}}
