# SimpleProject
Невелика бібліотека утиліт на TypeScript для Node.js. У ній є функції для типових задач: add підсумовує числа, capitalize робить першу літеру рядка великою, formatNumber форматує число із заданою точністю, groupBy<T> групує масив об'єктів за ключем. Також є клас Logger з рівнями логування silent, info і debug. Налаштування задаються через змінні оточення у файлі .env (APP_PRECISION, LOG_LEVEL) і перевіряються за схемою zod під час запуску.

Інструкції запуску:
1. npm i - встановлює залежності проєкту (dependencies і devDependencies) у node_modules.
2. Створити у корені проєкту файл .env з наступними значеннями:
  APP_PRECISION=3
  LOG_LEVEL=debug
3. npm run demo - запускає src/demo.ts і демонструє роботу утиліт у консолі.
4. npm run build - збирає бібліотеку в папку dist/.

Опис версії:
0.1.0(https://github.com/DaraGinger/SimpleProject/releases/tag/v0.1.0) - до файлу index.ts були додані функція add для знаходження суми двох чисел з типізацією any і функція capitalize робить першу літеру рядка великою з типізацією any.
0.2.0(https://github.com/DaraGinger/SimpleProject/releases/tag/v0.2.0) - тип any у функціях add і capitalize замінено на базові типи number і string. MINOR, бо API не змінився і сумісність збережена.
0.3.0(https://github.com/DaraGinger/SimpleProject/releases/tag/v0.3.0) — створено складний тип NumberFormatOptions і функцію formatNumber, яка форматує число з заданою точністю. MINOR, бо додано нову функцію без порушення сумісності.
0.4.0(https://github.com/DaraGinger/SimpleProject/releases/tag/v0.4.0) - створення інтерфейсу User і generic-функції groupBy<T> групує масив об'єктів за ключем. MINOR, бо це нова можливість, сумісність збережено.
0.5.0(https://github.com/DaraGinger/SimpleProject/releases/tag/v0.5.0) - створено файл config.ts, який завантажує змінні з .env і перевіряє їх через zod, та клас Logger з рівнями логування silent, info і debug. formatNumber тепер бере точність за замовчуванням з APP_PRECISION. MINOR, бо додано нові можливості без порушення сумісності.
1.0.0(https://github.com/DaraGinger/SimpleProject/releases/tag/v1.0.0) — стабілізовано публічний API: усі експорти зібрано в index.ts, ESLint забороняє any, у package.json додано поля exports/types, налаштовано збірку в CJS/ESM. MAJOR, бо API зафіксовано як стабільний.
2.0.0(https://github.com/DaraGinger/SimpleProject/releases/tag/v2.0.0) — змінено сигнатуру add: тепер вона приймає масив чисел (add([2, 3, 4])) замість двох аргументів. MAJOR, бо це breaking change: старі виклики add(2, 3) більше не компілюються, тому виклики в demo.ts виправлено.

Приклади використання

import { add, capitalize, formatNumber, groupBy, Logger, type User } from 'simpleproject';

add — сума чисел (з версії 2.0.0 приймає масив чисел)
add([2, 3, 4]);  // 9
add([]);         // 0

capitalize — робить першу літеру рядка великою
capitalize('hello');  // 'Hello'

formatNumber — форматує число із заданою точністю
formatNumber(123.456, { precision: 1 });  // '123.5'
formatNumber(123.456);                    // '123.456' (точність береться з APP_PRECISION=3)

groupBy — групує масив об'єктів за ключем
const users: User[] = [
  { id: 1, name: 'Alice' },
  { id: 2, name: 'Bob' },
  { id: 3, name: 'Alice' },
];
groupBy(users, 'name');
// {
//   Alice: [ { id: 1, name: 'Alice' }, { id: 3, name: 'Alice' } ],
//   Bob:   [ { id: 2, name: 'Bob' } ]
// }
groupBy(users, 'age');  // помилка компіляції: ключа 'age' немає в User

Logger — логування з рівнями silent, info, debug
const logger = new Logger('debug');
logger.info('Application started');  // [INFO] Application started
logger.debug('Extra debug info');    // [DEBUG] Extra debug info

const quiet = new Logger('silent');
quiet.info('Hello');  // нічого не виводиться

new Logger('verbose');  // помилка компіляції: допустимі лише 'silent' | 'info' | 'debug'
