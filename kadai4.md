#課題2
使用する画像は[Jellyfish.jpg]を使用する。  
Penguins.jpgは1024×768の正方ピクセルのディジタルカラー画像である。

---

>clear; % 変数のオールクリア

>ORG=imread('Jellyfish.jpg'); % 原画像の入力
>ORG=rgb2gray(ORG); % カラー画像を白黒濃淡画像へ変換
>imagesc(ORG); colormap(gray); colorbar;
>pause;

•![4-1.png](https://github.com/noritama101/MATLAB-Image-Processing-Technology/wiki/images/1-3.png)　　
図3 1/4画像


>imhist(ORG); % ヒストグラムの表示