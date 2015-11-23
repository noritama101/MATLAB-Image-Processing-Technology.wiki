# 課題1
clear; % 変数のオールクリア

ORG=imread('Penguins.jpg'); % 原画像の入力  
imagesc(ORG); axis image; % 画像の表示  
pause; % 一時停止  

•![1-1.png](https://github.com/noritama101/MATLAB-Image-Processing-Technology/wiki/images/1-1.png)

IMG = imresize(ORG,0.5); % 画像の縮小  
IMG2 = imresize(IMG,2,'box'); % 画像の拡大  
imagesc(IMG2); axis image; % 画像の表示  
pause; % 一時停止  

•![1-2.png](https://github.com/noritama101/MATLAB-Image-Processing-Technology/wiki/images/1-2.png)

IMG = imresize(IMG,0.5); % 画像の縮小  
IMG2 = imresize(IMG,4,'box'); % 画像の拡大  
imagesc(IMG2); axis image; % 画像の表示  
pause; % 一時停止  

•![1-3.png](https://github.com/noritama101/MATLAB-Image-Processing-Technology/wiki/images/1-3.png)

IMG = imresize(IMG,0.5); % 画像の縮小  
IMG2 = imresize(IMG,8,'box'); % 画像の拡大  
imagesc(IMG2); axis image; % 画像の表示  
pause; % 一時停止  

•![1-4.png](https://github.com/noritama101/MATLAB-Image-Processing-Technology/wiki/images/1-4.png)

IMG = imresize(IMG,0.5); % 画像の縮小  
IMG2 = imresize(IMG,16,'box'); % 画像の拡大  
imagesc(IMG2); axis image; % 画像の表示  
pause; % 一時停止  

•![1-5.png](https://github.com/noritama101/MATLAB-Image-Processing-Technology/wiki/images/1-5.png)

IMG = imresize(IMG,0.5); % 画像の縮小  
IMG2 = imresize(IMG,32,'box'); % 画像の拡大  
imagesc(IMG2); axis image; % 画像の表示  

•![1-6.png](https://github.com/noritama101/MATLAB-Image-Processing-Technology/wiki/images/1-6.png)