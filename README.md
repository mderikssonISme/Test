<!DOCTYPE html>
<html lang="sv">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Tysk till Svensk Orduppdelare & Träningsprogram</title>
  <script src="https://cdn.tailwindcss.com"></script>
</head>

<body class="min-h-screen bg-gradient-to-br from-blue-100 to-indigo-200 flex items-center justify-center p-6">
  <div class="bg-white/90 backdrop-blur-sm rounded-2xl shadow-xl p-8 max-w-3xl w-full">
    <h1 class="text-3xl font-bold text-center text-indigo-700 mb-6">
      Tysk till Svensk Orduppdelare & Träningsprogram
    </h1>

    <!-- Steg 1: Klistra in text -->
    <div id="inputSection">
      <p class="text-gray-600 mb-4 text-center">
        Klistra in tysk text nedan – programmet delar upp den i ord, översätter dem till svenska och låter dig sedan öva.
      </p>

      <textarea id="inputText" rows="6"
        class="w-full p-3 border border-indigo-300 rounded-lg focus:ring-2 focus:ring-indigo-500 focus:border-indigo-500 mb-4"
        placeholder="Klistra in tysk text här..."></textarea>

      <div class="flex justify-center">
        <button onclick="splitAndTranslate()"
          class="px-6 py-2 bg-indigo-600 text-white rounded-lg hover:bg-indigo-700 transition-colors duration-300">
          Dela upp och översätt
        </button>
      </div>
    </div>

    <!-- Steg 2: Visa tabell -->
    <div id="tableSection" class="mt-6 hidden">
      <h2 class="text-xl font-semibold text-indigo-800 mb-3">Ord och översättningar:</h2>
      <div class="overflow-x-auto">
        <table class="min-w-full divide-y divide-indigo-200">
          <thead class="bg-indigo-50">
            <tr>
              <th class="px-4 py-2 text-left text-sm font-medium text-indigo-700">Tyska ord</th>
              <th class="px-4 py-2 text-left text-sm font-medium text-indigo-700">Svenska översättning</th>
            </tr>
          </thead>
          <tbody id="wordsContainer" class="divide-y divide-indigo-100 bg-white"></tbody>
        </table>
      </div>

      <div class="flex justify-center mt-6">
        <button onclick="startPractice()"
          class="px-6 py-2 bg-green-600 text-white rounded-lg hover:bg-green-700 transition-colors duration-300">
          Börja träna
        </button>
      </div>
    </div>

    <!-- Steg 3: Träningsläge -->
    <div id="practiceSection" class="mt-6 hidden text-center">
      <h2 class="text-xl font-semibold text-indigo-800 mb-4">Övning</h2>
      <p class="text-gray-700 mb-2">Översätt det här tyska ordet till svenska:</p>

      <div class="text-2xl font-bold text-indigo-700 mb-4" id="germanWord"></div>

      <input id="answerInput" type="text"
        class="border border-indigo-300 rounded-lg p-2 w-64 text-center focus:ring-2 focus:ring-indigo-500 mb-4"
        placeholder="Skriv översättning här..." />

      <div>
        <button onclick="checkAnswer()"
          class="px-6 py-2 bg-indigo-600 text-white rounded-lg hover:bg-indigo-700 transition-colors duration-300">
          Svara
        </button>
      </div>

      <p id="feedback" class="mt-4 text-lg font-medium"></p>
    </div>
  </div>

  <script>
    let wordPairs = []; // [{de: 'haus', sv: 'hus'}, ...]
    let currentIndex = 0;

    async function splitAndTranslate() {
      const text = document.getElementById("inputText").value.trim();

      if (!text) {
        alert("Klistra in text först!");
        return;
      }

      // Dela upp i ord och ta bort skiljetecken
      const words = text
        .toLowerCase()
        .replace(/[.,!?;:"()]/g, "")
        .split(/\s+/)
        .filter(Boolean);

      const uniqueWords = [...new Set(words)];
      const tableBody = document.getElementById("wordsContainer");
      tableBody.innerHTML = "";

      document.getElementById("inputSection").classList.add("hidden");
      document.getElementById("tableSection").classList.remove("hidden");

      wordPairs = [];

      for (const word of uniqueWords) {
        const translation = await translateWord(word);
        wordPairs.push({ de: word, sv: translation || "(ingen översättning)" });

        const tr = document.createElement("tr");
        tr.innerHTML = `
          <td class="px-4 py-2 text-gray-800">${word}</td>
          <td class="px-4 py-2 text-gray-700">${translation || "(ingen översättning)"}</td>
        `;
        tableBody.appendChild(tr);
      }
    }

    async function translateWord(word) {
      try {
        const res = await fetch(
          `https://api.mymemory.translated.net/get?q=${encodeURIComponent(word)}&langpair=de|sv`
        );
        const data = await res.json();
        return data.responseData.translatedText;
      } catch (e) {
        console.error("Fel vid översättning:", e);
        return null;
      }
    }

    function startPractice() {
      if (wordPairs.length === 0) return;
      currentIndex = 0;
      document.getElementById("tableSection").classList.add("hidden");
      document.getElementById("practiceSection").classList.remove("hidden");
      showNextWord();
    }

    function showNextWord() {
      if (currentIndex >= wordPairs.length) {
        document.getElementById("germanWord").textContent = "Alla ord klara! 🎉";
        document.getElementById("answerInput").style.display = "none";
        return;
      }

      const { de } = wordPairs[currentIndex];
      document.getElementById("germanWord").textContent = de;
      document.getElementById("answerInput").value = "";
      document.getElementById("feedback").textContent = "";
    }

    function checkAnswer() {
      const input = document.getElementById("answerInput").value.trim().toLowerCase();
      const correct = wordPairs[currentIndex].sv.toLowerCase();

      if (input === correct) {
        document.getElementById("feedback").textContent = "✅ Rätt!";
        document.getElementById("feedback").className = "mt-4 text-green-600 font-medium";
        currentIndex++;
        setTimeout(showNextWord, 800);
      } else {
        document.getElementById("feedback").textContent = `❌ Fel! Rätt svar är: "${wordPairs[currentIndex].sv}"`;
        document.getElementById("feedback").className = "mt-4 text-red-600 font-medium";
      }
    }
  </script>
</body>
</html>
