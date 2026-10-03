# External Application hacks
### Attach to thunderbird by @stefonarch
```bash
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
```bash
#!/bin/bash
notify-send -u low -t 2000 "Uploading $1"
THUMB="$(curl -X POST "https://api.imgur.com/3/upload" -F "image=@\"$1\"" | jq ".data.link" -r)"
notify-send -u low -t 2000 "Uploading $2"
IMAGE="$(curl -X POST "https://api.imgur.com/3/upload" -F "image=@\"$2\"" | jq ".data.link" -r)"
notify-send -u low -t 2000 "[url=$IMAGE][img]$THUMB[/img][/url]"
printf "[url=$IMAGE][img]$THUMB[/img][/url]" | xsel -ib
```

### GPS
`gps %lat %lon`
```bash
#!/bin/bash
if (($# == 2)) && [[ "$1" =~ ^[+-]?[0-9]+([.][0-9]+)?$ ]] && [[ "$2" =~ ^[+-]?[0-9]+([.][0-9]+)?$ ]]; then
    read TEXT < <(curl -s "https://nominatim.openstreetmap.org/reverse?lat=${1}&lon=${2}&format=json" | jq ".display_name" -r)
else
    QUERY="$*"
    read TEXT < <(curl -sL 'https://nominatim.openstreetmap.org/search?q='"${QUERY// /%20}"'&format=json' | jq '.[0].display_name, .[0].lon, .[0].lat' -r)
fi

V="N"; [[ "$1" = "-"* ]] && V="S"
H="E"; [[ "$2" = "-"* ]] && H="W"
read GPS < <(LC_ALL=C printf "%.3f°%s, %.3f°%s" ${1#-} ${V} ${2#-} ${H})
notify-send "$GPS" "$TEXT"
```
# phototonic -f
```bash
#!/bin/bash
# get a random, non-bright and warm image from  /usr/share/wallpapers
phototonic -f '/!bright warm' /usr/share/wallpapers | shuf | head -n1
```
# Wallpaper commands
* feh --bg-fill
* pcmanfm-qt --set-wallpaper