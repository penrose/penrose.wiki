* Filter out long-term GitHub issues with `-label:bucket-list` or focus on active ones with `label:active`
* If your emacs TeX mode is interfering with viewing Style programs, try `M-x bibtex-mode`
* To find and replace strings (from `OLD` to `NEW`) over all Style programs: `find . -type f -name "*.sty" -print0 | xargs -0 sed -i '' -e 's/OLD/NEW/g'`