Используются контейнеры Linux

docker run -it --name zilon_teamcity-server -v D:/Teamcity/teamcity_server/datadir:/data/teamcity_server/datadir -v D:/TeamCity/teamcity_server/logs:/opt/teamcity/logs -p 8111:8111 jetbrains/teamcity-server