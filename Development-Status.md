## Where is the HearthStats Uploader up to?

The HearthStats Uploader works for most people, most of the time — but it's not yet perfect. Here's the development status as at 4 May 2014:

### Platforms

<table>
<thead>
  <tr>
	<th>Platform</th>
	<th>Supported?</th>
	<th>Notes</th>
  </tr>
</thead>
<tbody>
  <tr>
	<td><b>Windows</b></td>
	<td>:black_circle: Yes </td>
	<td>
		<ul>
			<li>Works in windowed mode</li>
			<li><i>Does not</i> work full-screen</li>
		</ul>
	</td>
  </tr>
  <tr>
	<td><b>Mac (OS&nbsp;X)</b></td>
	<td>:black_circle: Yes</td>
	<td>
		<ul>
			<li>Works in windowed mode</li>
			<li>Work in full-screen mode</li>
		</ul>
	</td>
  </tr>
  <tr>
	<td><b>iPad (iOS)</b></td>
	<td>:red_circle: No</td>
	<td>
		<ul>
			<li>iOS security means HearthStatus Uploader could not work directly on an iPad</li>
			<li>AirPlay mirroring would theoretically allow a Mac to monitor Hearthstone running on an iPad, but this would require a commercial third-party app and isn't yet supported in the HearthStats Uploader.</li>
		</ul>
	</td>
  </tr>
</tbody>
</table>

### Detection

The HearthStats Uploader works by monitoring the Hearthstone game window, analysing pixels and text on the screen to detect what is going on. Detection is good enough now, but there's still more to do:

| Element           | Detection            | Notes                                                                         |
| ----------------- | -------------------- | ----------------------------------------------------------------------------- |
| **Ranked Mode**   | :black_circle: Good  | Your rank is detected using OCR, but currently unable to detect legendary rank   |
| **Casual Mode**   | :black_circle: Good  |                                                                               |
| **Arena Mode**    | :white_circle: OK    | Start and end of arena run is detected indirectly, but your prizes (deck, gold, dust, cards etc) are not detected  |
| **Basic Decks**   | :red_circle: Poor    | Basic decks are not detected, HearthStats expects that you're playing custom decks |
| **Custom Decks**  | :white_circle: OK    | Reliably detects which deck you're playing with, but does not perform OCR on deck names so decks must be manually assigned to slots |
| **Hero/Class**    | :white_circle: OK    | Detects your class and opponent's class most of the time, but a number of people have filed bug reports saying it has problems. Does not (yet) detect golden heroes |
| **Victory/Defeat** | :black_circle: Good | Pretty reliable now    													   |
| **Collection**    | :red_circle: Poor    | No support (yet!) for detecting your collection or what cards are in your deck |
