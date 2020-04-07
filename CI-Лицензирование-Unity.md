1. Создать файл лицензии

docker run -it gableroux/unity3d:2018.3.11f1 bash
cd /opt/Unity/Editor
./Unity -quit -batchmode -nographics -logFile -createManualActivationFile
cat Unity_v2018.3.11f1.alf

2. Полученный файл скормить https://license.unity3d.com/manual

3. Полученный файл зашифровать через openssl

4. Полученную строку загнать в CIPHER в CI