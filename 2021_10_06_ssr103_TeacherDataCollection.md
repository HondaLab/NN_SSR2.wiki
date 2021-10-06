# ssr103をラジコンで一次元画像データdata1500個を収集する
## anticlockwise:
![ssr103_anticlockwise](https://user-images.githubusercontent.com/67769865/136192343-206b6e4b-988d-4efa-9d16-7e91e0206b19.png)
### robot visual angle video(anticlockwise):
https://muroranit-my.sharepoint.com/:f:/g/personal/20043068_mmm_muroran-it_ac_jp/EvhGJ3wnLTBEoowG3GhwwMgB4zxOxG-HsK1P83mSZhXjdw?e=ha19CK
## clockwise
![ssr103_clockwise](https://user-images.githubusercontent.com/67769865/136192518-5b9abcfc-8e51-4baa-a1c6-33d0fa6fdce4.png)
### robot visual angle video(clockwise):
https://muroranit-my.sharepoint.com/:f:/g/personal/20043068_mmm_muroran-it_ac_jp/EpKupNhhRP9ImnWeW7Am_G8B-hQfrtKtcxKJsstG2n_14Q?e=lDjxfM
# ニューラルネットワークで学習
## parameter
 one middle layer and 1000 neuron.   
Adam:Epoch=5000,Alpha=0.001,Beta1=0.9,Beta2=0.999,Eps=1e-08,Eta=0.3,Weight_Decay_Rate=0
## 学習結果
### 　anticlockwise
Left motor output:
[TrainWeight_LeftOutput.pdf](https://github.com/HondaLab/NN_SSR2/files/7293343/TrainWeight_LeftOutput.pdf)
right motor output:
[TrainWeight_rightOutput.pdf](https://github.com/HondaLab/NN_SSR2/files/7293346/TrainWeight_rightOutput.pdf)
### 　clockwise
Left motor output:
[TrainWeight_LeftOutput.pdf](https://github.com/HondaLab/NN_SSR2/files/7293354/TrainWeight_LeftOutput.pdf)
right motor output:
[TrainWeight_rightOutput.pdf](https://github.com/HondaLab/NN_SSR2/files/7293355/TrainWeight_rightOutput.pdf)

# ddd
![TrainWeight_LeftOutput](https://user-images.githubusercontent.com/67769865/136196237-5067ecd3-1446-4a74-ab0e-d72b2d93366f.png)

