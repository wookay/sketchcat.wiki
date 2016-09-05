```
Usage: sketchtool <command> [<args>]
                  [--formats=<string> | -f <string>]
                  [--use-id-for-name{=YES|NO} | --no-use-id-for-name | -n {<YES|NO>}]
                  [--item=<string> | -i <string>]
                  [--items=<string> | -a <string>]
                  [--background=<string> | -g <string>]
                  [--compression=<float> | -c <float>]
                  [--version | -v] [--outputJSON=<path> | -J <path>]
                  [--include-symbols{=YES|NO} | --no-include-symbols | - {<YES|NO>}]
                  [--bounds=<rectangle> | -b <rectangle>]
                  [--reveal{=YES|NO} | --no-reveal | -r {<YES|NO>}]
                  [--scales=<path> | -s <path>]
                  [--compact{=YES|NO} | --no-compact | -k {<YES|NO>}]
                  [--overwriting{=YES|NO} | --no-overwriting | -V {<YES|NO>}]
                  [--trimmed{=YES|NO} | --no-trimmed | -t {<YES|NO>}]
                  [--group-contents-only{=YES|NO} | --no-group-contents-only | -G {<YES|NO>}]
                  [--help | -h]
                  [--include-namespaces{=YES|NO} | --no-include-namespaces | -N {<YES|NO>}]
                  [--progressive{=YES|NO} | --no-progressive | -p {<YES|NO>}]
                  [--save-for-web{=YES|NO} | --no-save-for-web | -w {<YES|NO>}]
                  [--output=<path> | -o <path>]

Commands:
	dump                 Dump out the structure of a document as JSON.

	export artboards     Export one or more artboards
	export layers        Export one or more layers
	export pages         Export an area from one or more pages
	export slices        Export one or more slices

	help                 Show this help message.

	list artboards       List information on the document's artboards.
	list formats         List the supported export formats.
	list layers          List information on all of the document's layers.
	list pages           List information on the document's pages.
	list slices          List information on the document's slices.

	metadata             List the metadata for a document.
	notes                Output the release notes.
	show                 Show the location of the various sketch folders.


See ‘sketchtool help <command>’ for more information on a specific command.
```