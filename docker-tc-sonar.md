Используются контейнеры Linux

docker run -it --name zilon_teamcity-server -v D:/Teamcity/teamcity_server/datadir:/data/teamcity_server/datadir -v D:/TeamCity/teamcity_server/logs:/opt/teamcity/logs -p 8111:8111 jetbrains/teamcity-server

docker run -it -e SERVER_URL="http://172.17.0.3:8111"  -v D:/Teamcity/teamcity_agent/datadir:/data/teamcity_agent/conf --name=zilon_teamcity_agent  jetbrains/teamcity-agent