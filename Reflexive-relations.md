```javascript
const {Lair, Factory} = require('lair-db');
const faker = require('faker'); // npm install faker
const lair = Lair.getLair();

const Dir = Factory.create({
  attrs: {
    name() {
      return faker.internet.domainWord();
    },
    dirs: Factory.hasMany('dir', 'parent', {reflexive: true, depth: 4}),
    parent: Factory.hasOne('dir', 'dirs'),
    files: Factory.hasMany('file', 'dir')
  },
  createRelated: {
    dirs() {
      return Math.round(Math.random() * 6);
    },
    files() {
      return Math.round(Math.random() * 5);
    }
  }
});

const File = Factory.create({
  attrs: {
    name() {
      return faker.system.fileName('', '');
    },
    dir: Factory.hasOne('dir', 'files')
  }
});

lair.registerFactory(Dir, 'dir');
lair.registerFactory(File, 'file');
lair.createRecords('dir', 1);

const rootDir = lair.getOne('dir', '1');

function printDir(dir, offset) {
  dir.dirs.forEach(dir => {
    console.log(offset, dir.name);
    printDir(dir, offset + '\t');
  });
  dir.files.forEach(file => console.log(offset, file.name));
}

printDir(rootDir, '');
```