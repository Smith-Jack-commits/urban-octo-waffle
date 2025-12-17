#othhon b站视频爬虫
#首先，安装好requests   这个代码 pin install requsets
import requests
#在网页设置打开开发者工具中，网络状态，重新刷新b站视频，找到视频和音频
url = "" #先尝试爬视频，复制视频的url链接填入
wz= {'user-agent':"","referer":''}   #user_agent 以及referer 安装网页上的填入即可
res=requests.get(url,headers = wz)
open("视频.mp4",'wb').write(res.content)
#同上操作，爬音频
url = ""  
wz= {'user-agent':"","referer":''}
res=requests.get(url,headers = wz)
open("音频.mp3",'wb').write(res.content)
#在合成方面，安装moviepy   pip install moviepy
from moviepy import *
video = VideoFileClip('视频.mp4')
audio = AudioFileClip('音频.mp3')
hc = video.with_audio(audio)
hc.write_videofile("完整的视频.mp4")
print(res.status_code)
