# External Application hacks
### Attach to thunderbird by @stefonarch
```
#!/bin/bash                                                                                                                                                                                                                                                      
# Resize parameters
WIDTH=1200
#HEIGHT=600
TEMP_DIR=$(mktemp -d)
attachment_args=()

for img in "$@"; do
    [ -f "$img" ] || continue
    base=$(basename "$img")
    out="$TEMP_DIR/$base"
    magick "$img" -resize "${WIDTH}" "$out"
    attachment_args+=("$out")
done
attachment_list=$(IFS=,; echo "${attachments[*]}")
thunderbird -compose "subject='Pictures',attachment='$(IFS=,; echo "${attachment_args[*]:1}")'"
```

### Imgur upload (wonky, imgur quotas a lot)
`imgur.sh %tf %f`
```
#!/bin/bash
notify-send -u low -t 2000 "Uploading $1"
THUMB="$(curl -X POST "https://api.imgur.com/3/upload" -F "image=@\"$1\"" | jq ".data.link" -r)"
notify-send -u low -t 2000 "Uploading $2"
IMAGE="$(curl -X POST "https://api.imgur.com/3/upload" -F "image=@\"$2\"" | jq ".data.link" -r)"
notify-send -u low -t 2000 "[url=$IMAGE][img]$THUMB[/img][/url]"
printf "[url=$IMAGE][img]$THUMB[/img][/url]" | xsel -ib
```

# Wallpaper commands
* feh --bg-fill
* pcmanfm-qt --set-wallpaper