const chatBox = document.getElementById("chat-box");
const userInput = document.getElementById("user-input");
const sendBtn = document.getElementById("send-btn");

async function sendMessage() {
  const message = userInput.value.trim();
  if (!message) return;
  
  chatBox.innerHTML += `<p><strong>Bạn:</strong> ${message}</p>`;
  userInput.value = "";

  const response = await fetch("https://api.monkedev.com/fun/chat", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ msg: message })
  });

  const data = await response.json();
  chatBox.innerHTML += `<p><strong>Bot:</strong> ${data.response}</p>`;
  chatBox.scrollTop = chatBox.scrollHeight;
}

sendBtn.onclick = sendMessage;
userInput.addEventListener("keypress", e => {
  if (e.key === "Enter") sendMessage();
});
