
**# 下载页面保存成 111.htm**

```
#!/bin/bash
set -e

if [ $# -ne 1 ]; then
    echo "[ERROR] Usage: $0 dirname"
    exit
fi

dir_name=$1

[ -d "${dir_name}" ] || mkdir -p "${dir_name}"

cd "${dir_name}"

cat ~/Downloads/111.htm|grep ".mp3"|awk -F' ' '{print $5;}'|awk -F'?' '{print $1;}'|awk -F'"' '{print $2}' |grep "nseaud"|xargs -I {} curl -O -J {}
```


**# 合并当前目录下nseaud*.mp3 开头的文件**
```
brew install ffmpeg
```

```
#!/bin/bash
set -eu

concat_str="concat:"
for f in $(ls nseaud*.mp3);
do
   [ -e ${f}.ts ] && { rm -f ${f}.ts; }
   ffmpeg -i ${f} -c copy -bsf:v h264_mp4toannexb -f mpegts ${f}.ts
   concat_str=$(echo "${concat_str}${f}.ts|")
done
ffmpeg -i "${concat_str}" -c copy -bsf:a aac_adtstoasc output.mp4

ffmpeg -i output.mp4 output.mp3
```