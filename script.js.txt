script.js


// RL VERTICAL - LIGA MARKETING

const CONFIG = {
    whatsapp: "5551999636979",
    email: "rlverticalpoa@gmail.com",

    // Preencher após criar os formulários no Tally.
    tallyLead: "",
    tallyCurriculo: ""
};

// MENU RESPONSIVO

const menuButton = document.querySelector(".menu-toggle");
const menu = document.querySelector(".nav-menu");

function closeMenu() {
    if (!menu || !menuButton) return;

    menu.classList.remove("open");
    menuButton.setAttribute("aria-expanded", "false");
}

if (menuButton && menu) {

    menuButton.addEventListener("click", () => {
        const open = menu.classList.toggle("open");
        menuButton.setAttribute("aria-expanded", String(open));
    });

    menu.querySelectorAll("a").forEach(link => {
        link.addEventListener("click", closeMenu);
    });

    document.addEventListener("keydown", event => {
        if (event.key === "Escape") closeMenu();
    });

}

// ANO AUTOMÁTICO DO RODAPÉ

document.querySelectorAll(".year").forEach(element => {
    element.textContent = new Date().getFullYear();
});

// FORMULÁRIO COMERCIAL VIA WHATSAPP

const leadForm = document.getElementById("lead-fallback");

if (leadForm) {

    leadForm.addEventListener("submit", event => {

        event.preventDefault();

        const data = new FormData(leadForm);

        const message = [
            "Olá, Ricardo! Vim pelo site da RL Vertical.",
            "",
            "Gostaria de solicitar uma avaliação.",
            "",
            "Nome: " + data.get("nome"),
            "Condomínio/empresa: " + data.get("condominio"),
            "WhatsApp: " + data.get("telefone"),
            "E-mail: " + (data.get("email") || "Não informado"),
            "Cidade: " + data.get("cidade"),
            "Serviço: " + data.get("servico"),
            "",
            "Descrição da necessidade:",
            data.get("mensagem") || "A combinar."
        ].join("\n");

        const url =
            "https://wa.me/" +
            CONFIG.whatsapp +
            "?text=" +
            encodeURIComponent(message);

        window.location.href = url;

    });

}

// INTEGRAÇÃO COM OS FORMULÁRIOS TALLY

function loadTally(containerId, fallbackId, formId, title) {

    const container = document.getElementById(containerId);
    const fallback = document.getElementById(fallbackId);

    if (!container || !formId) return;

    // Aceita somente identificadores válidos do Tally.
    if (!/^[a-zA-Z0-9]+$/.test(formId)) return;

    const iframe = document.createElement("iframe");

    iframe.src =
        "https://tally.so/embed/" +
        formId +
        "?alignLeft=1&hideTitle=1&transparentBackground=1";

    iframe.title = title;
    iframe.width = "100%";
    iframe.height = "950";
    iframe.loading = "lazy";

    container.replaceChildren(iframe);
    container.hidden = false;

    if (fallback) fallback.hidden = true;

    const directLink = document.createElement("a");
    directLink.href = "https://tally.so/r/" + formId;
    directLink.textContent = "Abrir formulário em uma nova aba";
    directLink.target = "_blank";
    directLink.rel = "noopener";
    directLink.className = "text-link";

    container.appendChild(directLink);
}

loadTally(
    "lead-tally",
    "lead-fallback",
    CONFIG.tallyLead,
    "Formulário comercial RL Vertical"
);

loadTally(
    "career-tally",
    "career-fallback",
    CONFIG.tallyCurriculo,
    "Formulário de recrutamento RL Vertical"
);

// IDENTIFICAÇÃO DE IMAGENS AUSENTES

document.querySelectorAll("img").forEach(img => {

    const handleError = () => {

        console.warn("Imagem não localizada:", img.getAttribute("src"));

        img.style.minHeight = "80px";
        img.style.backgroundColor = "#eeeeee";

    };

    img.addEventListener("error", handleError);

    if (img.complete && img.naturalWidth === 0) {
        handleError();
    }

});
