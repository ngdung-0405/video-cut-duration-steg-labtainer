# video-cut-duration-steg-labtainer

Labtainer: giau tin trong video bang do dai giu frame sau chuyen canh.

## Tai lab bang imodule

```bash
imodule https://raw.githubusercontent.com/ngdung-0405/video-cut-duration-steg-labtainer/main/video-cut-duration-steg.tar.gz
labtainer video-cut-duration-steg
python3 generate_cover.py --output cover.mkv
python3 detect_cuts.py cover.mkv
python3 embed_duration.py cover.mkv stego.mkv secret.txt
python3 extract_duration.py stego.mkv duration.key
checkwork
