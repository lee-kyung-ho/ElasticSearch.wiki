input {
  jdbc {
    jdbc_driver_library => "/usr/share/logstash/bin/mysql-connector-java-5.1.36.jar"
    jdbc_driver_class => "com.mysql.jdbc.Driver"
    jdbc_connection_string => "jdbc:mysql://121.254.208.31:3306/DMP"
    jdbc_user => notice
    jdbc_password => "--shxltmad$%"
    tracking_column => "unix_ts_in_secs"
    use_column_value => true
    tracking_column_type => "numeric"
    last_run_metadata_path => "/home/notice/template/logstash-SK_DMP_CAMPAIGN_R"
    statement => "SELECT id
                        ,uid
                        ,seg
                        ,regday
                        ,UNIX_TIMESTAMP(regday) AS unix_ts_in_secs
                   FROM SK_DMP_CAMPAIGN_R
                  WHERE (UNIX_TIMESTAMP(regday) > :sql_last_value AND regday < NOW())
                  ORDER BY regday ASC"
    jdbc_fetch_size => 1000
  //jdbc_paging_enabled => "true"
  //jdbc_page_size => 200000
  }
 }

filter {
  mutate {
    copy => { "id" => "[@metadata][_id]"}
    remove_field => ["id", "@version", "unix_ts_in_secs"]
  }
  date {
    match => ["regday", "yyyy-MM-dd'T'HH:mm:ss.SSS"]
    target => "regday"
    timezone => 'Asia/Seoul'
  }
}

output {
//stdout { codec =>  "rubydebug"}
  elasticsearch {
      hosts => ["121.254.208.200:9200"]
      index => "dmp_test"
      document_id => "%{[@metadata][_id]}"
      manage_template => true
      template => "/home/notice/template/logstash-dmp.json"
      template_name => "dmp_test"
      template_overwrite => true
      user => "elastic"
      password => "NpcN7LA1pmmz-AWnlxBF"
      schedule => "* 3 * * *"
      ssl => true
      ssl_certificate_verification => false
  }
}