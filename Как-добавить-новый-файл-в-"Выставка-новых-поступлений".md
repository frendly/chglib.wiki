1. Создаем новый файл в формате markdown: pages/BENex/2023/BENex08.md
2. Указываем у файла служебный заголовок, этот текст будет выводиться как заголовок страницы в теге `h1`
	```
	---
	title: Бюллетень № 08  (15 - 27 июня  2023)
	---
	```
3. При использовании html нужно указывать теги, в markdown для этого используются более простые спец символы

	Было:
	```
	1.<b> Биофизика.</b>-2022.-Т.67,
	<a  href="https://elibrary.ru/contents.asp?id=48667885"> № 4</a>,
	<a  href="https://elibrary.ru/contents.asp?id=49363957"> № 5</a>.
	<hr>

	2.<b> Биохимия.</b>-2022.-Т.87,
	<a  href="https://elibrary.ru/contents.asp?id=48643752"> № 6</a>,
	<a  href="https://elibrary.ru/contents.asp?id=49098789"> № 7</a>.
	<hr>
	```

	Стало:
	```
	1. **Биофизика.**-2022.-Т.67,
	[№ 4](https://elibrary.ru/contents.asp?id=48667885),
	[№ 5](https://elibrary.ru/contents.asp?id=49363957).

	2. **Биохимия.**-2022.-Т.87,
	[№6](https://elibrary.ru/contents.asp?id=48643752),
	[№7](https://elibrary.ru/contents.asp?id=49098789).
	```