## 将MySQL以及PSQL数据备份到PSQL数据库

### 将MySQL数据备份到 PSQL 
- 一个工具，<a href='https://github.com/semicoyoung/mysql-postgresql-converter'>在这里</a>
- 可能需要修改添加的地方：
	-	需要添加对datetime转换的支持
	```js
		elif type.startswith("datetime("):
			type = "timestamp with time zone"
			extra = extra.replace("NOT NULL", "")
	```


- 执行步骤

	- 先把MySQLdump文件处理好

		- dump 某个库

				mysqldump --compatible=postgresql --default-character-set=utf8 -r mysqldumpfile.mysql -u root db_name -p
				
		- 如果想dump某个库的某些表, 需要在db_name 后面加上要dump的表名

				mysqldump --compatible=postgresql --default-character-set=utf8 -r mysqldumpfile.mysql -h host -P port -u root -ppassword db_name table_1_name table_2_name
				
		- 其他条件可参考 mysql 官方文档 mysqldump 相关的部分, <a href='https://dev.mysql.com/doc/refman/5.7/en/mysqldump.html'>在这里</a>

	- 然后通过 db_converter.py 文件，将 mysqldumpfile.mysql 转换成 psql的dump 文件

		- 在转换之前，可能需要添加修改对 datetime 的支持

				elif type.startswith("datetime("):
					type = "timestamp with timw zone"
					extra = extra.replare("NOT NULL", "")
					
		- 然之后执行转换

				python db_converter.py mysqldumpfile.mysql psqldumpfile.psql
				
	- 现在有了一份 PSQL的dump文件，已经可以直接导入数据了，但是因为已经存在的索引的原因，会比较慢，可以执行以下的命令，通过move_drop_indexes.ed文件，将dump文件中关于索引的操作移动到前面（在我的Mac电脑上执行会直接返回一个 “ ？”，不知道为什么）

			ed -s psqldumpfile.psql < move_drop_indexes.ed
			
	- 最后，将数据dump到 PSQL数据库, 相关参数指令可以具体参考psql官方文档 pd_dump相关的部分, <a href='https://www.postgresql.org/docs/8.4/static/app-pgdump.html'>在这里</a>

			psql -f psqldumpfile.psql -d target_db_name

### 将PSQL数据备份到PSQL

- 直接dump, 指定dump的表，亦可以不指定，dump一个库的全部表

		pg_dump -x -h source_host -p source_port -U source_username -d source_database_name -t table_1_name table_2_name | psql -h target_host -p target_port -U target_username target_database_name



### 一个完整的例子(node脚本)

```js
'use strict';

const DataTask = function() {};
const that = module.exports = new DataTask();
const qs = require('querystring');
const SequelizeAuto = require('sequelize-auto');
const cp = require('child_process');
const exec = thunkify(cp.exec);

const targetDbConfig = config.targetDbConfig;
const targetDb = new Sequelize(targetDbConfig.dbname, targetDbConfig.username, targetDbConfig.password, {
  host: targetDbConfig.host,
  port: targetDbConfig.port,
  dialect: targetDbConfig.dialect,
  logging: undefined,
});

DataTask.prototype.init = function* (task) {
  console.log('init')
};

// check executability
DataTask.prototype.isExecutable = function* (task) {
  return true;
};

DataTask.prototype.exeTask = function* (task) {
  console.time('init');
  yield init();
  console.timeEnd('init');

  const sourceDbs = {
    dbAthene: {
      db: 'ATHENE',
      tables: ['ss_product', 'ss_course'],
    },
    dbOrderV2: {
      db: 'ORDERV2',
      tables:[
        'order',
        'order_product',
      ],
    },
    dbDataRc: {
      db: 'DATARC',
      tables: [
        'ac_identity', 'ad_account', 'ad_direction', 'ad_material', 'ad_media', 'ad_orientation', 'ad_pattern', 'ad_terminal', 'ad_type',
        'app_index_statistics', 'br_cookie_entry_tag', 'br_session', 'br_session_pv_seq', 'cookie_first_entry',
        'department',
        'hmci', 'hmkw', 'hmmd', 'hmpl', 'hmsr', 'map_hmmd_ad',
        'im_promotion_vendor_report',
        'site',
      ],
    },
    dbPay: {
      db: 'PAY',
      tables: [
        'order_payment',
      ],
    },
    dbApollon: {
      db: 'APOLLON',
      tables: [
        'zk_crm2_conversation_session',
        'zk_crm2_clue',
        'zk_organization',
      ],
    }
  };
  for (let key in sourceDbs) {
    const dbConfig = config[key];
    let sequelizeQueryInterface = dbs[sourceDbs[key].db].getQueryInterface();
    let tables = sourceDbs[key].tables || (yield sequelizeQueryInterface.showAllTables());
    console.log(new Date(), dbConfig, tables);
    if (dbConfig.dialect === 'mysql') {
      console.time('migrateMysql');
      yield migrateMysql(targetDbConfig, dbConfig, tables, sourceDbs[key].db);
      console.timeEnd('migrateMysql');
    } else if (dbConfig.dialect === 'postgres') {
      console.time('migratePsql');
      yield migratePsql(targetDbConfig, dbConfig, tables);
      console.timeEnd('migratePsql');
    }
  }
  return true;
};

const getSchemas = function (auto) {
  return new Promise(function (fulfill, reject) {
    auto.run(function(err) {
      if (err) {
        reject();
      } else {
        fulfill();
      }
    })
  });
};

DataTask.prototype.terminate = function* (task) {
  return true;
};

const init = function* () {
  let script = `psql -h ${targetDbConfig.host} -p ${targetDbConfig.port} -U ${targetDbConfig.username} ${targetDbConfig.dbname} -t -c \"select \'drop table \\\"' || tablename || '\\\" cascade;\' from pg_tables where schemaname=\'public\' \" | psql -h ${targetDbConfig.host} -p ${targetDbConfig.port} -U ${targetDbConfig.username} ${targetDbConfig.dbname}`;
  console.log(new Date(), script);
  yield exec(script);
};

const migrateMysql = function* (destConfig, srcConfig,tables) {
  if (!tables.length) {
    return true;
  }

  let temp = [];
  for (let i = 0, len = tables.length; i < len; i++) {
    if (!tables[i].toString().toLowerCase().match(/sequelize|sqlresult|mc_operation_log/)) {
      temp.push(tables[i]);
    }
  }
  tables = temp;

  let script = '';
  try {
    script = `rm ${srcConfig.dbname}.*sql`;
    console.log(new Date(), script);
    yield exec(script);
  } catch (err) {}

  //todo: get mysql dump file
  script = `mysqldump --compatible=postgresql --default-character-set=utf8 -h ${srcConfig.host} -P ${srcConfig.port} -u ${srcConfig.username} -p${srcConfig.password} ${srcConfig.dbname} `
    + tables.join(' ') + ` -r ${srcConfig.dbname}` + '.mysql';
  console.log(new Date(),'----script: ', script);
  yield exec(script, {maxBuffer: 200 * 1024 * 1024});

  //todo: converter to psql dump file
  script = `python db_converter.py ${srcConfig.dbname}.mysql ${srcConfig.dbname}.psql`;
  yield exec(script, {maxBuffer: 200 * 1024 * 1024});

  console.log(new Date(),'----script: ',script);

  //todo: drop index first
  // script = `ed -s ${srcConfig.dbname}.psql < move_drop_indexes.ed`;
  // yield exec(script);

  //todo: dump data to psql
  try {
    script = `psql -h ${destConfig.host} -p ${destConfig.port} -U ${destConfig.username} ${destConfig.dbname} -f ${srcConfig.dbname}.psql`;
    console.log(new Date(), '----script: ',script);
    yield exec(script, {maxBuffer: 200 * 1024 * 1024});
  } catch (err) {
    console.log(err);
  }

  //todo: alter table name
  script = `psql -h ${targetDbConfig.host} -p ${targetDbConfig.port} -U ${targetDbConfig.username} ${targetDbConfig.dbname} -t -c \'`;
  for (let i = tables.length; i--; ) {
    script += ' ALTER TABLE "' + tables[i] + '"RENAME TO "' + srcConfig.dbname + '_' + tables[i] + '";';
  }
  script +='\'';
  console.log(new Date(), '----script: ',script);
  yield exec(script, {maxBuffer: 200 * 1024 * 1024});
};

const migratePsql = function* (destConfig, srcConfig, tables) {
  if (!tables.length) {
    return true;
  }
  // generate dump and import script
  let script = `pg_dump -x -h ${srcConfig.host} -p ${srcConfig.port} -U ${srcConfig.username} -d ${srcConfig.dbname} `
    + '-t ' + tables.join(' -t ')
    + ` | psql -h ${destConfig.host} -p ${destConfig.port} -U ${destConfig.username} ${destConfig.dbname}`;
  console.log(new Date(), script);
  yield exec(script);

  // generate rename table script
  script = `psql -h ${targetDbConfig.host} -p ${targetDbConfig.port} -U ${targetDbConfig.username} ${targetDbConfig.dbname} -t -c \'`;
  for (let i = tables.length; i--; ) {
    if (tables[i].match(/Sequelize/)) {
      continue
    }
    script += 'ALTER TABLE "' + tables[i] + '" RENAME TO "' + srcConfig.dbname + '_' + tables[i] + '";';
  }
  script += '\'';
  console.log(new Date(), script);
  yield exec(script);
};
```