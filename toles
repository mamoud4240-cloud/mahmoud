import React, { useState, useEffect, useRef } from 'react';
import { 
  BookOpen, 
  Award, 
  Layers, 
  MessageSquare, 
  Sparkles, 
  Volume2, 
  ArrowRight, 
  CheckCircle2, 
  XCircle, 
  RefreshCw, 
  HelpCircle, 
  ChevronRight, 
  FileText, 
  GraduationCap, 
  RotateCcw, 
  Flame, 
  Play, 
  Info,
  ChevronLeft,
  Check,
  Globe,
  Lock,
  Wand2,
  Brain
} from 'lucide-react';

// Predefined config
const apiKey = "";
const appId = typeof __app_id !== 'undefined' ? __app_id : 'legal-english-companion';

// Core Study Data
const modulesData = [
  {
    id: 1,
    title: "Unit 1: The Legal Profession",
    subtitle: "Solicitors, Barristers & Civil Courts",
    icon: GraduationCap,
    objectives: [
      "Distinguish between Solicitors and Barristers in England & Wales",
      "Understand the English civil claim process and courts",
      "Master essential collocations for starting a legal claim",
      "Correctly apply prepositions in legal letter writing"
    ],
    theory: [
      {
        heading: "Solicitors vs. Barristers",
        content: "In England and Wales, the legal profession is divided. Solicitors deal directly with clients, handle everyday legal matters (wills, conveyancing, corporate drafting), and prepare cases for trial. Barristers are specialist advocates who wear wigs and robes, have a 'right of audience' in all courts, and are usually instructed by solicitors rather than directly by clients."
      },
      {
        heading: "Civil Claim Procedure",
        content: "When initiating litigation, the claimant files a claim form (particulars of claim) with the court. The court then serves this claim on the defendant. The defendant must reply by filing either an acknowledgment of service, a defence, or a counterclaim within specific time limits."
      },
      {
        heading: "Key Collocations",
        terms: [
          { term: "To issue a claim", definition: "To officially start legal proceedings in a civil court." },
          { term: "To serve a writ", definition: "To deliver formal court papers or a summons to the defendant." },
          { term: "To pass the bar", definition: "To qualify as a barrister and gain rights to practice." },
          { term: "To draft a pleading", definition: "To write formal court documents outlining a party's case." }
        ]
      },
      {
        heading: "Crucial Prepositions",
        terms: [
          { term: "To act on behalf of", definition: "Representing a client in negotiations or court." },
          { term: "To qualify as", definition: "To complete training and become officially registered (e.g., qualify as a solicitor)." },
          { term: "To specialize in", definition: "Focusing legal practice on one specific field, like intellectual property." },
          { term: "An agreement between", definition: "A contract executed by two or more legal entities." }
        ]
      }
    ],
    tips: "TOLES exams heavily test prepositions. Never write 'to specialize on a field'—it is always 'specialize in'!"
  },
  {
    id: 2,
    title: "Unit 2: The Language of Contract",
    subtitle: "Elements, Drafting & Key Clauses",
    icon: FileText,
    objectives: [
      "Identify the core elements of a binding contract",
      "Distinguish between conditions, warranties, and innominate terms",
      "Draft boilerplate clauses accurately",
      "Use modern, clear legal English instead of archaic legalese"
    ],
    theory: [
      {
        heading: "Key Elements of a Contract",
        content: "For a contract to be legally binding under common law, it must contain: (1) Offer, (2) Acceptance, (3) Consideration (the exchange of value, e.g., money for services), and (4) Intention to create legal relations. If any element is missing, the contract is void."
      },
      {
        heading: "Contract Terms & Remedies",
        content: "Breach of a condition (a vital term going to the root of the contract) allows the innocent party to terminate the agreement and claim damages. Breach of a warranty (a minor term) only permits a claim for damages, not termination."
      },
      {
        heading: "Important Contract Clauses",
        terms: [
          { term: "Force Majeure", definition: "Excuses parties from liability if an extraordinary, unforeseeable event (e.g., war, act of God) prevents performance." },
          { term: "Severability", definition: "Ensures that if one clause is found invalid, the remainder of the contract remains in force." },
          { term: "Liquidated Damages", definition: "An agreed, pre-determined sum payable in the event of a breach, reflecting a genuine pre-estimate of loss." },
          { term: "Indemnification", definition: "An undertaking by one party to compensate the other for specific liability or loss." }
        ]
      }
    ],
    tips: "Ensure Liquidated Damages represent a genuine pre-estimate of loss. If they are excessive and punitive, courts will strike them down as a 'penalty clause'."
  },
  {
    id: 3,
    title: "Unit 3: The Law of Tort",
    subtitle: "Negligence, Liability & Remedies",
    icon: Award,
    objectives: [
      "Understand the difference between tortious and contractual liability",
      "Formulate the test for establishing professional negligence",
      "Differentiate between physical, emotional, and economic loss",
      "Examine key tort defense arguments"
    ],
    theory: [
      {
        heading: "Contract vs. Tort",
        content: "While contract law is based on voluntary agreements between parties, tort law imposes civil duties regardless of consent. Torts protect individuals from civil wrongs, including bodily harm, property damage, and financial loss caused by another's wrongful acts."
      },
      {
        heading: "Establishing Negligence",
        content: "To successfully claim negligence, a claimant must prove three things: (1) The defendant owed them a duty of care, (2) The defendant breached that duty of care, and (3) The breach caused direct, foreseeable damage (causation and proximity)."
      },
      {
        heading: "Common Torts",
        terms: [
          { term: "Professional Negligence", definition: "A professional (lawyer, doctor, accountant) failing to meet the standard of care of their peer group." },
          { term: "Nuisance", definition: "Unreasonable interference with a person's use or enjoyment of their land." },
          { term: "Trespass", definition: "Direct and intentional physical entry onto land in possession of another." },
          { term: "Defamation", definition: "The publication of a false statement that damages a person's reputation (slander if oral, libel if written)." }
        ]
      }
    ],
    tips: "The leading case for the duty of care in English Law is Donoghue v Stevenson [1932], introducing the famous 'Neighbor Principle'."
  },
  {
    id: 4,
    title: "Unit 4: Language of Banking & Finance",
    subtitle: "Loans, Accounts & Collateral Security",
    icon: BookOpen,
    objectives: [
      "Master banking transaction vocabulary",
      "Analyze the lender-borrower relationship and security documents",
      "Differentiate fixed charges and floating charges",
      "Express interest rates, covenants, and maturity schedules"
    ],
    theory: [
      {
        heading: "Credit and Security",
        content: "When a bank extends credit, they often require security (collateral) to protect against default. Security can take the form of a mortgage over real property, a charge over bank accounts, or a floating charge over general company assets."
      },
      {
        heading: "Fixed vs. Floating Charges",
        content: "A fixed charge attaches to specific, identifiable assets (like a building) and prevents the owner from selling it without consent. A floating charge covers dynamic assets that change daily (like stock-in-trade) allowing the business to trade normally until a event of default crystallizes the charge."
      },
      {
        heading: "Financial Terminology",
        terms: [
          { term: "Principal Sum", definition: "The original amount of money lent, excluding interest." },
          { term: "Default in Payment", definition: "Failure to pay principal or interest when due under the loan agreement." },
          { term: "Guarantor", definition: "A third party who promises to fulfill a borrower's obligations if the borrower defaults." },
          { term: "Insolvency", definition: "The state of being unable to pay debts as they fall due." }
        ]
      }
    ],
    tips: "TOLES exercises frequently require students to complete sentences using financial prepositions such as 'interest charged AT 5%' or 'secured AGAINST assets'."
  }
];

const flashcardsData = [
  { term: "Lien", definition: "A right to keep possession of property belonging to another person until a debt owed by that person is discharged.", category: "Banking & Finance" },
  { term: "Tortfeasor", definition: "A person who commits a civil wrong (a tort).", category: "Law of Tort" },
  { term: "Caveat Emptor", definition: "Latin for 'let the buyer beware'. The buyer is responsible for checking the quality of goods before purchasing.", category: "Latin Maxims" },
  { term: "Indemnify", definition: "To compensate someone for harm or loss, or secure someone against legal liability.", category: "Contract Law" },
  { term: "Particulars of Claim", definition: "A formal court document written by the claimant detailing the exact allegations and legal basis of the civil claim.", category: "Legal Profession" },
  { term: "Liquidated Damages", definition: "A contractually agreed sum that the parties designate as damages in the event of a breach.", category: "Contract Law" },
  { term: "Vicarious Liability", definition: "Legal responsibility imposed on one person (e.g. an employer) for the torts committed by another (e.g. an employee).", category: "Law of Tort" },
  { term: "Ultra Vires", definition: "Latin for 'beyond the powers'. Acts done beyond the legal scope or authority of an entity.", category: "Latin Maxims" },
  { term: "Specific Performance", definition: "An equitable remedy where the court orders the breaching party to perform their exact obligations under the contract.", category: "Contract Law" },
  { term: "Injunction", definition: "A judicial order restraining a person from beginning or continuing an action, or compelling them to do a specific act.", category: "Remedies" },
  { term: "Covenant", definition: "A formal solemn promise or agreement in a contract to do or not do a specific action.", category: "Banking & Finance" },
  { term: "Proximity", definition: "The legal closeness or relationship between parties required to establish a duty of care in negligence.", category: "Law of Tort" }
];

const matchCollocationsData = [
  { id: 1, left: "Enter into", right: "a binding contract", matchId: "contract" },
  { id: 2, left: "Issue", right: "a civil claim", matchId: "claim" },
  { id: 3, left: "Owe", right: "a duty of care", matchId: "duty" },
  { id: 4, left: "Serve", right: "a writ on the defendant", matchId: "writ" },
  { id: 5, left: "Commit", right: "a breach of agreement", matchId: "breach" },
  { id: 6, left: "Mitigate", right: "the financial loss", matchId: "loss" }
];

const interactiveQuizzes = [
  {
    question: "The claimant decided to ______ a civil lawsuit against the contractor who breached the build agreement.",
    options: ["make", "file", "lay", "charge"],
    correct: 1,
    explanation: "Under legal English terminology, a claimant 'files' or 'issues' a lawsuit or claim. 'Make' and 'lay' are incorrect in this formal context."
  },
  {
    question: "A barrister generally has full right of ______ in all courts of England and Wales, whereas a solicitor historically had limited rights.",
    options: ["audience", "hearing", "presence", "pleading"],
    correct: 0,
    explanation: "The official legal phrase is 'right of audience' which refers to the right to appear and speak as an advocate in court."
  },
  {
    question: "The builder is liable ______ damages caused to the surrounding properties during construction.",
    options: ["with", "for", "to", "by"],
    correct: 1,
    explanation: "The correct preposition matching the adjective 'liable' when referring to responsibility for damage is 'liable for'. (e.g. Liable for damages)."
  },
  {
    question: "Which term describes a minor contract term, the breach of which only entitles the innocent party to sue for damages, not terminate the agreement?",
    options: ["Condition", "Warranty", "Boilerplate", "Innominate"],
    correct: 1,
    explanation: "A warranty is a minor term. A condition is a core term that allows termination of contract upon breach."
  },
  {
    question: "The contract contains a ______ clause to protect the parties if an unpredictable 'act of God' prevents either party from fulfilling obligations.",
    options: ["liquidated damages", "severability", "force majeure", "indemnity"],
    correct: 2,
    explanation: "A 'force majeure' clause governs performance failures resulting from natural disasters, wars, or other unforeseen catastrophic events."
  },
  {
    question: "In the law of torts, the duty of care test requires a sufficient degree of legal closeness, known as ______.",
    options: ["vicariousness", "proximity", "causation", "liability"],
    correct: 1,
    explanation: "Proximity refers to the necessary legal relationship or physical/temporal closeness required to establish a duty of care."
  },
  {
    question: "To prevent a competitor from using their trademark during litigation, the company applied for an interlocutory ______.",
    options: ["indemnity", "injunction", "arbitration", "specific performance"],
    correct: 1,
    explanation: "An injunction is a court order that stops a party from doing something. An 'interlocutory' injunction is a temporary one issued during trial."
  },
  {
    question: "A bank holds a ______ charge over a company's fluctuating assets, which only crystallizes upon default.",
    options: ["fixed", "floating", "secured", "variable"],
    correct: 1,
    explanation: "A floating charge floats over changing assets (like stock or cash) and crystallizes (becomes a fixed charge) if the company defaults."
  }
];

const draftingPrompts = [
  {
    id: 1,
    scenario: "Rewrite this informal email sentence into formal Legal English suitable for a contract:",
    informal: "If you don't pay us back on time, we are gonna charge you an extra 5% interest on top of the regular amount every month.",
    samplePerfect: "In the event of default in payment, interest shall accrue on the outstanding principal sum at a rate of 5% per annum, calculated monthly.",
    keywords: ["event of default", "accrue", "outstanding", "principal", "interest rate"]
  },
  {
    id: 2,
    scenario: "Rewrite this poorly drafted warranty clause using active, modern Legal English:",
    informal: "It is agreed by the seller that all of the items bought by the buyer will be free from stuff that is broken or doesn't work for a year.",
    samplePerfect: "The Seller warrants that the Goods shall be free from defects in materials and workmanship for a period of twelve (12) months from the date of delivery.",
    keywords: ["warrants", "Goods", "free from defects", "materials", "workmanship", "period of"]
  }
];

const presetLegaleseClauses = [
  {
    title: "Dense Indemnification Indenture",
    clause: "Now this indenture witnesseth that in consideration of the premises hereinafter contained, the Indemnifier hereby covenants, promises, and agrees to and with the Indemnified to save, defend, keep harmless, and indemnify the Indemnified from and against all manner of actions, suits, proceedings, costs, charges, damages, and expenses whatsoever which may be sustained by reason of the performance thereof."
  },
  {
    title: "Clumsy Boilerplate Waiver",
    clause: "The failure of either party at any time or times to require performance of any provision hereof shall in no manner affect its right at a later time to enforce the same, nor shall any waiver by either party of any breach of any provision hereof be taken or held to be a waiver of any succeeding breach of any such provision."
  },
  {
    title: "Interest on Late Payment (Archaic)",
    clause: "In the event that the Borrower fails to make punctual payment of any installment of interest or principal herein specified when the same shall fall due, then and in such event, the Borrower shall stand liable to pay supplemental penal interest at a rate of five per centum per month on all outstanding sums until full satisfaction is attained."
  }
];

const maxims = [
  { term: "Consensus ad idem", meaning: "Meeting of minds; mutual agreement required to form a valid contract." },
  { term: "Prima facie", meaning: "At first sight; accepted as correct until proven otherwise." },
  { term: "Ab initio", meaning: "From the beginning (e.g. void ab initio)." },
  { term: "Force Majeure", meaning: "Superior force; uncontrollable event preventing contract performance." },
  { term: "Damnum sine injuria", meaning: "Loss or damage without any legal wrong or violation of legal rights." }
];

export default function App() {
  // Navigation State
  const [activeTab, setActiveTab] = useState('home');
  const [selectedModule, setSelectedModule] = useState(modulesData[0]);

  // App Progress State (saved in localStorage if possible)
  const [xp, setXp] = useState(() => {
    const saved = localStorage.getItem('legal_english_xp');
    return saved ? parseInt(saved, 10) : 120;
  });
  const [completedLessons, setCompletedLessons] = useState(() => {
    const saved = localStorage.getItem('legal_english_lessons');
    return saved ? JSON.parse(saved) : [1];
  });
  const [streak, setStreak] = useState(3);

  // Flashcards State
  const [flashcardIndex, setFlashcardIndex] = useState(0);
  const [isFlipped, setIsFlipped] = useState(false);
  const [ttsLoading, setTtsLoading] = useState(false);
  const [audioUrl, setAudioUrl] = useState(null);

  // Collocation Game State
  const [matchedPairs, setMatchedPairs] = useState([]);
  const [selectedLeft, setSelectedLeft] = useState(null);
  const [collocationMessage, setCollocationMessage] = useState("");

  // Quiz State
  const [quizIndex, setQuizIndex] = useState(0);
  const [selectedAnswer, setSelectedAnswer] = useState(null);
  const [quizSubmitted, setQuizSubmitted] = useState(false);
  const [quizScore, setQuizScore] = useState(0);
  const [quizCompleted, setQuizCompleted] = useState(false);

  // Gemini API Powered Dynamic Quiz States
  const [dynamicQuizActive, setDynamicQuizActive] = useState(false);
  const [dynamicQuizTopic, setDynamicQuizTopic] = useState("Contracts & Boilerplate");
  const [dynamicQuizLoading, setDynamicQuizLoading] = useState(false);
  const [dynamicQuizQuestion, setDynamicQuizQuestion] = useState(null);
  const [dynamicQuizSelected, setDynamicQuizSelected] = useState(null);
  const [dynamicQuizSubmitted, setDynamicQuizSubmitted] = useState(false);
  const [dynamicQuizScore, setDynamicQuizScore] = useState(0);
  const [dynamicQuizTotal, setDynamicQuizTotal] = useState(0);
  const [dynamicQuizError, setDynamicQuizError] = useState("");

  // Drafting State
  const [draftInput, setDraftInput] = useState("");
  const [draftFeedback, setDraftFeedback] = useState("");
  const [draftScore, setDraftScore] = useState(null);
  const [isDraftEvaluating, setIsDraftEvaluating] = useState(false);
  const [currentDraftPrompt, setCurrentDraftPrompt] = useState(draftingPrompts[0]);

  // Legalese Simplifier States
  const [draftingSubTab, setDraftingSubTab] = useState("challenges"); // "challenges" or "simplifier"
  const [legaleseInput, setLegaleseInput] = useState("");
  const [simplifiedOutput, setSimplifiedOutput] = useState("");
  const [isSimplifying, setIsSimplifying] = useState(false);

  // AI Legal Tutor Chat State
  const [messages, setMessages] = useState([
    {
      role: 'assistant',
      text: "Hello! I am Rosemary Atkins, your Legal English AI Tutor. I can explain complex legal definitions, clarify Latin maxims, check your contract clauses, or simulate a professional legal consultation. How can I assist you with the coursebook today?"
    }
  ]);
  const [chatInput, setChatInput] = useState("");
  const [isChatSending, setIsChatSending] = useState(false);
  const chatEndRef = useRef(null);

  // Daily Maxim
  const [currentMaxim, setCurrentMaxim] = useState(maxims[0]);

  useEffect(() => {
    // Save progress updates
    localStorage.setItem('legal_english_xp', xp);
    localStorage.setItem('legal_english_lessons', JSON.stringify(completedLessons));
  }, [xp, completedLessons]);

  useEffect(() => {
    chatEndRef.current?.scrollIntoView({ behavior: 'smooth' });
  }, [messages]);

  // Change Daily Maxim occasionally
  useEffect(() => {
    const idx = Math.floor(Math.random() * maxims.length);
    setCurrentMaxim(maxims[idx]);
  }, [activeTab]);

  // PCM to WAV conversion utility for Gemini TTS
  const pcmToWav = (pcmBase64, sampleRate = 24000) => {
    try {
      const binaryString = atob(pcmBase64);
      const buffer = new Uint8Array(binaryString.length);
      for (let i = 0; i < binaryString.length; i++) {
        buffer[i] = binaryString.charCodeAt(i);
      }

      const wavHeader = new ArrayBuffer(44);
      const view = new DataView(wavHeader);
      
      // "RIFF"
      view.setUint32(0, 0x52494646, false);
      // file length - 8
      view.setUint32(4, 36 + buffer.length, true);
      // "WAVE"
      view.setUint32(8, 0x57415645, false);
      // "fmt " chunk
      view.setUint32(12, 0x666d7420, false);
      // chunk size (16)
      view.setUint32(16, 16, true);
      // compression code (1 for PCM)
      view.setUint16(20, 1, true);
      // number of channels (1)
      view.setUint16(22, 1, true);
      // sample rate
      view.setUint32(24, sampleRate, true);
      // byte rate
      view.setUint32(28, sampleRate * 2, true);
      // block align
      view.setUint16(32, 2, true);
      // bits per sample (16)
      view.setUint16(34, 16, true);
      // "data" chunk
      view.setUint32(36, 0x64617461, false);
      // chunk length
      view.setUint32(40, buffer.length, true);

      const blob = new Blob([wavHeader, buffer], { type: 'audio/wav' });
      return URL.createObjectURL(blob);
    } catch (err) {
      console.error("PCM conversion failed", err);
      return null;
    }
  };

  // Text-to-Speech call to Gemini API
  const handlePronounce = async (text) => {
    if (ttsLoading) return;
    setTtsLoading(true);
    setAudioUrl(null);

    let delay = 1000;
    let base64Audio = null;

    for (let i = 0; i < 4; i++) {
      try {
        const payload = {
          contents: [{ parts: [{ text: `Say clearly: ${text}` }] }],
          generationConfig: {
            responseModalities: ["AUDIO"],
            speechConfig: {
              voiceConfig: {
                prebuiltVoiceConfig: {
                  voiceName: "Kore" // Sophisticated, steady voice
                }
              }
            }
          },
          model: "gemini-2.5-flash-preview-tts"
        };

        const response = await fetch(
          `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-tts:generateContent?key=${apiKey}`,
          {
            method: "POST",
            headers: { "Content-Type": "application/json" },
            body: JSON.stringify(payload)
          }
        );

        if (!response.ok) throw new Error("TTS API error status " + response.status);
        const result = await response.json();
        base64Audio = result.candidates?.[0]?.content?.parts?.[0]?.inlineData?.data;
        if (base64Audio) break;
      } catch (err) {
        if (i === 3) {
          console.error("Failed final retry for speech generation", err);
        } else {
          await new Promise(resolve => setTimeout(resolve, delay));
          delay *= 2;
        }
      }
    }

    if (base64Audio) {
      const url = pcmToWav(base64Audio, 24000);
      if (url) {
        setAudioUrl(url);
        const audio = new Audio(url);
        audio.play().catch(e => console.error("Audio playback error", e));
      }
    } else {
      // Browser Speech Synthesis Fallback
      const synth = window.speechSynthesis;
      if (synth) {
        const utterance = new SpeechSynthesisUtterance(text);
        utterance.lang = 'en-GB';
        synth.speak(utterance);
      }
    }
    setTtsLoading(false);
  };

  // Call Gemini model for Chat or Drafting Advice
  const callGeminiModel = async (prompt, systemPrompt) => {
    let delay = 1000;
    for (let i = 0; i < 5; i++) {
      try {
        const response = await fetch(
          `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent?key=${apiKey}`,
          {
            method: "POST",
            headers: { "Content-Type": "application/json" },
            body: JSON.stringify({
              contents: [{ parts: [{ text: prompt }] }],
              systemInstruction: systemPrompt ? { parts: [{ text: systemPrompt }] } : undefined
            })
          }
        );
        if (!response.ok) throw new Error(`HTTP error! status: ${response.status}`);
        const data = await response.json();
        return data.candidates?.[0]?.content?.parts?.[0]?.text || "No response received.";
      } catch (error) {
        if (i === 4) throw error;
        await new Promise(resolve => setTimeout(resolve, delay));
        delay *= 2;
      }
    }
  };

  // AI-Assisted Drafting Advisor API call
  const handleDraftEvaluation = async () => {
    if (!draftInput.trim()) return;
    setIsDraftEvaluating(true);
    setDraftFeedback("");
    setDraftScore(null);

    const userDraft = draftInput.trim();
    const systemPrompt = `You are Rosemary Atkins, an expert assessor for the TOLES (Test of Legal English Skills) exams. Evaluate the user's re-drafting of an informal sentence into professional, modern commercial legal English. Keep your critique encouraging but rigorous. Focus on correct preposition usage, precise legal verbs (collocations), and active, modern commercial vocabulary rather than dry legalese.`;
    
    const prompt = `
      Scenario: ${currentDraftPrompt.scenario}
      Informal original: "${currentDraftPrompt.informal}"
      Target Perfect drafting sample: "${currentDraftPrompt.samplePerfect}"
      
      User's Attempt: "${userDraft}"
      
      Please analyze the user's attempt. 
      Respond with structured advice including:
      1. Overall Grade (A to F)
      2. Strengths of their draft.
      3. Specific grammar/word-choice corrections (especially regarding prepositions or collocations).
      4. A suggested alternative that matches professional standards.
      Format your response beautifully with Markdown.
    `;

    try {
      const responseText = await callGeminiModel(prompt, systemPrompt);
      setDraftFeedback(responseText);
      
      // Deduce a clean mock visual score based on grade inside response text
      let score = 75;
      if (responseText.includes("Grade A") || responseText.includes("A+")) score = 95;
      else if (responseText.includes("Grade B")) score = 85;
      else if (responseText.includes("Grade C")) score = 70;
      else if (responseText.includes("Grade D")) score = 55;
      setDraftScore(score);
      
      // Award XP for effort!
      setXp(prev => prev + 25);
    } catch (err) {
      console.error(err);
      // Fallback evaluation if offline/API fails
      let count = 0;
      currentDraftPrompt.keywords.forEach(kw => {
        if (userDraft.toLowerCase().includes(kw.toLowerCase())) count++;
      });
      const scorePercentage = Math.round((count / currentDraftPrompt.keywords.length) * 100);
      setDraftScore(scorePercentage || 40);
      setDraftFeedback(`### Evaluation Completed Offline (Fallback Engine)\n\n* **Keywords Found**: ${count} out of ${currentDraftPrompt.keywords.length}\n* **Draft Analysis**: You included some useful terms. A professional drafting style would be: *"${currentDraftPrompt.samplePerfect}"*.\n* Try to practice using official collocations such as: **${currentDraftPrompt.keywords.join(', ')}**.`);
    } finally {
      setIsDraftEvaluating(false);
    }
  };

  // Gemini API Powered Legalese Simplifier & Analyzer
  const handleSimplifyLegalese = async () => {
    if (!legaleseInput.trim()) return;
    setIsSimplifying(true);
    setSimplifiedOutput("");

    const systemPrompt = "You are a premier commercial law drafting coach and advisor. You advocate for plain legal English and are an expert in simplifying dense, antiquated legalese into clear, modern, and legally binding provisions without altering the core risk-allocation profile.";

    const prompt = `
      Archaic Legalese Clause:
      "${legaleseInput.trim()}"

      Please perform an exhaustive analysis and provide:
      1. **Plain English Alternative**: Rewrite the clause completely into crisp, active, modern commercial legal English.
      2. **Archaic terms removed**: List and explain the elimination of redundant doublets/triplets, dry jargon (e.g. "witnesseth", "hereinafter", "heretofore"), and long passive structures.
      3. **TOLES Learning Takeaways**: Point out the essential collocations or prepositions featured in this transaction class that might appear in TOLES Higher or Advanced exams.
      
      Format your response beautifully using clean markdown headings.
    `;

    try {
      const result = await callGeminiModel(prompt, systemPrompt);
      setSimplifiedOutput(result);
      setXp(prev => prev + 35);
    } catch (err) {
      console.error(err);
      setSimplifiedOutput("### Error Processing simplifying request.\n\nPlease check your internet connection and verify that the Gemini API endpoint is accessible.");
    } finally {
      setIsSimplifying(false);
    }
  };

  // Gemini API Structured JSON dynamic TOLES question generator
  const handleGenerateDynamicQuestion = async (topic) => {
    setDynamicQuizLoading(true);
    setDynamicQuizError("");
    setDynamicQuizSubmitted(false);
    setDynamicQuizSelected(null);
    setDynamicQuizQuestion(null);

    const prompt = `Generate a rigorous, high-quality TOLES (Test of Legal English Skills) exam multiple choice question focused on the topic: ${topic}. 
    The question should test either correct preposition usage, precise legal collocations, or commercial vocabulary. 
    Provide exactly 4 options. Make sure only one option is correct. Give a detailed explanation of why that option is correct and why the others are incorrect.`;

    const systemPrompt = "You are a senior assessor for the TOLES (Test of Legal English Skills) exams. You write highly accurate questions with rigorous distractors.";

    let delay = 1000;
    for (let i = 0; i < 5; i++) {
      try {
        const response = await fetch(
          `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent?key=${apiKey}`,
          {
            method: "POST",
            headers: { "Content-Type": "application/json" },
            body: JSON.stringify({
              contents: [{ parts: [{ text: prompt }] }],
              systemInstruction: { parts: [{ text: systemPrompt }] },
              generationConfig: {
                responseMimeType: "application/json",
                responseSchema: {
                  type: "OBJECT",
                  properties: {
                    question: { type: "STRING" },
                    options: {
                      type: "ARRAY",
                      items: { type: "STRING" }
                    },
                    correctIndex: { type: "INTEGER" },
                    explanation: { type: "STRING" }
                  },
                  required: ["question", "options", "correctIndex", "explanation"]
                }
              }
            })
          }
        );
        
        if (!response.ok) throw new Error(`HTTP error! status: ${response.status}`);
        const data = await response.json();
        const parsed = JSON.parse(data.candidates?.[0]?.content?.parts?.[0]?.text);
        setDynamicQuizQuestion(parsed);
        setDynamicQuizLoading(false);
        return;
      } catch (error) {
        if (i === 4) {
          console.error(error);
          setDynamicQuizError("Failed to generate dynamic question. This may be due to key verification or endpoint timeouts. Try another topic or check back shortly.");
          setDynamicQuizLoading(false);
          return;
        }
        await new Promise(resolve => setTimeout(resolve, delay));
        delay *= 2;
      }
    }
  };

  // AI Legal Tutor Chat Submit
  const handleChatSubmit = async (e) => {
    e?.preventDefault();
    if (!chatInput.trim() || isChatSending) return;

    const userMessage = chatInput.trim();
    setMessages(prev => [...prev, { role: 'user', text: userMessage }]);
    setChatInput("");
    setIsChatSending(true);

    const systemPrompt = `You are Senior Solicitor and TOLES Examiner Rosemary Atkins. You are tutoring a legal professional using 'The Lawyer's English Language Coursebook'. You speak authoritatively, encouragingly, and with high linguistic precision. Always define complex terms by giving their ordinary meaning, their legal meaning, and a standard example of usage in a contract or court context. Keep replies highly organized.`;

    try {
      const responseText = await callGeminiModel(userMessage, systemPrompt);
      setMessages(prev => [...prev, { role: 'assistant', text: responseText }]);
      setXp(prev => prev + 5);
    } catch (err) {
      console.error(err);
      setMessages(prev => [...prev, { role: 'assistant', text: "Apologies, Counsel. A connection timeout occurred. To review definitions offline: Solicitors draft contracts and pleadings, Barristers present courtroom oral arguments, and civil negligence claims require proof of duty, breach, and proximate damage. Please try asking again!" }]);
    } finally {
      setIsChatSending(false);
    }
  };

  // Collocation Matcher Interaction
  const handleLeftClick = (item) => {
    setSelectedLeft(item);
    setCollocationMessage("");
  };

  const handleRightClick = (item) => {
    if (!selectedLeft) {
      setCollocationMessage("Select a verb on the left first!");
      return;
    }

    if (selectedLeft.matchId === item.matchId) {
      setMatchedPairs(prev => [...prev, selectedLeft.matchId]);
      setCollocationMessage(`Perfect match! "${selectedLeft.left} ${item.right}" is an essential collocation.`);
      setXp(prev => prev + 15);
      setSelectedLeft(null);
    } else {
      setCollocationMessage(`Incorrect match. Think about standard legal usage. Try again.`);
      setSelectedLeft(null);
    }
  };

  const handleResetCollocations = () => {
    setMatchedPairs([]);
    setSelectedLeft(null);
    setCollocationMessage("");
  };

  // Quiz Interaction
  const handleAnswerSelect = (index) => {
    if (quizSubmitted) return;
    setSelectedAnswer(index);
  };

  const handleQuizSubmit = () => {
    if (selectedAnswer === null) return;
    setQuizSubmitted(true);
    if (selectedAnswer === interactiveQuizzes[quizIndex].correct) {
      setQuizScore(prev => prev + 1);
      setXp(prev => prev + 20);
    }
  };

  const handleNextQuiz = () => {
    setSelectedAnswer(null);
    setQuizSubmitted(false);
    if (quizIndex + 1 < interactiveQuizzes.length) {
      setQuizIndex(prev => prev + 1);
    } else {
      setQuizCompleted(true);
      // Mark Unit 1 Completed if they finished quiz
      if (!completedLessons.includes(selectedModule.id)) {
        setCompletedLessons(prev => [...prev, selectedModule.id]);
      }
    }
  };

  const handleResetQuiz = () => {
    setQuizIndex(0);
    setSelectedAnswer(null);
    setQuizSubmitted(false);
    setQuizScore(0);
    setQuizCompleted(false);
  };

  return (
    <div className="min-h-screen bg-slate-950 text-slate-100 flex flex-col font-sans selection:bg-amber-500 selection:text-slate-900">
      
      {/* Premium Top Navigation Bar */}
      <header className="border-b border-slate-900 bg-slate-950/80 backdrop-blur-md sticky top-0 z-50 px-6 py-4 flex flex-wrap justify-between items-center gap-4">
        <div className="flex items-center gap-3">
          <div className="bg-gradient-to-tr from-amber-500 to-amber-600 text-slate-950 p-2.5 rounded-xl font-bold shadow-lg shadow-amber-500/15 flex items-center justify-center">
            <GraduationCap className="w-6 h-6 stroke-[2.5]" />
          </div>
          <div>
            <h1 className="text-lg font-bold tracking-tight bg-gradient-to-r from-white via-slate-100 to-slate-300 bg-clip-text text-transparent">
              LEGAL ENGLISH
            </h1>
            <p className="text-xs text-amber-500 font-semibold tracking-wider uppercase">Masterclass & TOLES Prep</p>
          </div>
        </div>

        {/* Dynamic Progress Badges */}
        <div className="flex items-center gap-4">
          <div className="flex items-center gap-2 bg-slate-900 border border-slate-800/80 px-4 py-2 rounded-xl text-sm font-medium shadow-inner">
            <Flame className="w-4 h-4 text-amber-500 fill-amber-500 animate-pulse" />
            <span className="text-slate-300">Streak:</span>
            <span className="text-amber-500 font-bold">{streak} days</span>
          </div>
          <div className="flex items-center gap-2 bg-slate-900 border border-slate-800/80 px-4 py-2 rounded-xl text-sm font-medium shadow-inner">
            <Sparkles className="w-4 h-4 text-amber-400" />
            <span className="text-slate-300">Mastery XP:</span>
            <span className="text-amber-500 font-extrabold">{xp}</span>
          </div>
          <div className="hidden sm:flex items-center gap-1.5 bg-amber-500/10 border border-amber-500/20 text-amber-400 text-xs font-semibold px-3 py-1.5 rounded-lg">
            <span>TOLES LEVEL: HIGHER</span>
          </div>
        </div>
      </header>

      {/* Main Container */}
      <div className="flex-1 flex flex-col md:flex-row max-w-[1600px] w-full mx-auto">
        
        {/* Navigation Sidebar */}
        <nav className="w-full md:w-64 p-6 border-b md:border-b-0 md:border-r border-slate-900 flex flex-col gap-2 shrink-0 bg-slate-950/40">
          <p className="text-[10px] font-bold tracking-widest text-slate-500 uppercase px-3 mb-2">Study Desk</p>
          
          <button 
            onClick={() => setActiveTab('home')}
            className={`w-full flex items-center gap-3 px-4 py-3 rounded-xl text-sm font-semibold transition-all duration-200 ${
              activeTab === 'home' 
                ? 'bg-amber-500 text-slate-950 shadow-md shadow-amber-500/10' 
                : 'text-slate-400 hover:text-slate-200 hover:bg-slate-900/60'
            }`}
          >
            <BookOpen className="w-4 h-4" />
            Overview Dashboard
          </button>

          <button 
            onClick={() => setActiveTab('modules')}
            className={`w-full flex items-center gap-3 px-4 py-3 rounded-xl text-sm font-semibold transition-all duration-200 ${
              activeTab === 'modules' 
                ? 'bg-amber-500 text-slate-950 shadow-md shadow-amber-500/10' 
                : 'text-slate-400 hover:text-slate-200 hover:bg-slate-900/60'
            }`}
          >
            <Layers className="w-4 h-4" />
            Coursebook Units
          </button>

          <p className="text-[10px] font-bold tracking-widest text-slate-500 uppercase px-3 mt-6 mb-2">Practice Arena</p>

          <button 
            onClick={() => setActiveTab('flashcards')}
            className={`w-full flex items-center gap-3 px-4 py-3 rounded-xl text-sm font-semibold transition-all duration-200 ${
              activeTab === 'flashcards' 
                ? 'bg-amber-500 text-slate-950 shadow-md shadow-amber-500/10' 
                : 'text-slate-400 hover:text-slate-200 hover:bg-slate-900/60'
            }`}
          >
            <Volume2 className="w-4 h-4" />
            Interactive Flashcards
          </button>

          <button 
            onClick={() => {
              setActiveTab('quiz');
              handleResetQuiz();
              setDynamicQuizActive(false);
            }}
            className={`w-full flex items-center gap-3 px-4 py-3 rounded-xl text-sm font-semibold transition-all duration-200 ${
              activeTab === 'quiz' 
                ? 'bg-amber-500 text-slate-950 shadow-md shadow-amber-500/10' 
                : 'text-slate-400 hover:text-slate-200 hover:bg-slate-900/60'
            }`}
          >
            <Award className="w-4 h-4" />
            TOLES Mock Exam
          </button>

          <button 
            onClick={() => {
              setActiveTab('collocations');
              handleResetCollocations();
            }}
            className={`w-full flex items-center gap-3 px-4 py-3 rounded-xl text-sm font-semibold transition-all duration-200 ${
              activeTab === 'collocations' 
                ? 'bg-amber-500 text-slate-950 shadow-md shadow-amber-500/10' 
                : 'text-slate-400 hover:text-slate-200 hover:bg-slate-900/60'
            }`}
          >
            <RefreshCw className="w-4 h-4" />
            Collocation Matcher
          </button>

          <p className="text-[10px] font-bold tracking-widest text-slate-500 uppercase px-3 mt-6 mb-2">Legal Skills</p>

          <button 
            onClick={() => {
              setActiveTab('drafting');
              setDraftInput("");
              setDraftFeedback("");
              setDraftScore(null);
              setDraftingSubTab("challenges");
            }}
            className={`w-full flex items-center gap-3 px-4 py-3 rounded-xl text-sm font-semibold transition-all duration-200 ${
              activeTab === 'drafting' 
                ? 'bg-amber-500 text-slate-950 shadow-md shadow-amber-500/10' 
                : 'text-slate-400 hover:text-slate-200 hover:bg-slate-900/60'
            }`}
          >
            <FileText className="w-4 h-4" />
            Drafting & Register Coach
          </button>

          <button 
            onClick={() => setActiveTab('tutor')}
            className={`w-full flex items-center gap-3 px-4 py-3 rounded-xl text-sm font-semibold transition-all duration-200 ${
              activeTab === 'tutor' 
                ? 'bg-amber-500 text-slate-950 shadow-md shadow-amber-500/10' 
                : 'text-slate-400 hover:text-slate-200 hover:bg-slate-900/60'
            }`}
          >
            <MessageSquare className="w-4 h-4 animate-bounce" />
            ✨ AI Study Buddy
          </button>

          {/* Info Card inside Sidebar */}
          <div className="mt-auto pt-6 border-t border-slate-900/85">
            <div className="bg-slate-900/50 border border-slate-900 rounded-xl p-4 text-xs">
              <div className="flex items-center gap-2 mb-2 text-amber-500 font-bold">
                <Info className="w-3.5 h-3.5" />
                <span>Textbook Reference</span>
              </div>
              <p className="text-slate-400 leading-relaxed">
                Study resources curated directly from <strong>Mason & Atkins Legal English Coursebook</strong>. Suitable for TOLES Foundation and Higher.
              </p>
            </div>
          </div>
        </nav>

        {/* Content Panel */}
        <main className="flex-1 p-6 md:p-8 overflow-y-auto">

          {/* TAB 1: HOME/OVERVIEW */}
          {activeTab === 'home' && (
            <div className="space-y-8 animate-fadeIn">
              
              {/* Custom Hero banner */}
              <div className="relative rounded-3xl overflow-hidden bg-gradient-to-r from-slate-900 via-slate-900 to-slate-950 border border-slate-800 p-8 md:p-10">
                <div className="absolute top-0 right-0 w-80 h-80 bg-amber-500/5 rounded-full blur-3xl"></div>
                <div className="relative z-10 max-w-2xl">
                  <span className="text-amber-500 font-bold tracking-widest text-[11px] uppercase bg-amber-500/10 px-3 py-1.5 rounded-full border border-amber-500/20">
                    Advancing Legal Careers
                  </span>
                  <h2 className="text-3xl md:text-4xl font-extrabold mt-4 tracking-tight leading-tight">
                    Welcome to the Legal English Study Suite
                  </h2>
                  <p className="text-slate-400 mt-3 text-base leading-relaxed">
                    Designed specifically around the curriculum of <strong>The Lawyer's English Language Coursebook</strong>. Enhance your command of commercial vocabulary, contractual collocations, and professional correspondence.
                  </p>
                  
                  <div className="flex flex-wrap gap-3 mt-6">
                    <button 
                      onClick={() => setActiveTab('modules')}
                      className="bg-amber-500 hover:bg-amber-600 text-slate-950 font-bold px-5 py-2.5 rounded-xl transition duration-200 flex items-center gap-2 text-sm shadow-lg shadow-amber-500/10"
                    >
                      <BookOpen className="w-4 h-4" /> Start Studying
                    </button>
                    <button 
                      onClick={() => setActiveTab('tutor')}
                      className="bg-slate-800 hover:bg-slate-700 border border-slate-700 hover:border-slate-600 text-slate-100 font-semibold px-5 py-2.5 rounded-xl transition duration-200 flex items-center gap-2 text-sm"
                    >
                      <Sparkles className="w-4 h-4 text-amber-500" /> ✨ Consult AI Tutor
                    </button>
                  </div>
                </div>
              </div>

              {/* Progress and Daily Maxim Grid */}
              <div className="grid grid-cols-1 md:grid-cols-3 gap-6">
                
                {/* Stats Card */}
                <div className="bg-slate-900/30 border border-slate-900 rounded-2xl p-6 flex flex-col justify-between">
                  <div>
                    <h3 className="text-sm font-bold text-slate-400 tracking-wide uppercase">Unit Progress</h3>
                    <div className="flex items-baseline gap-2 mt-4">
                      <span className="text-4xl font-extrabold text-white">{completedLessons.length}</span>
                      <span className="text-slate-500">/ {modulesData.length} Completed</span>
                    </div>
                  </div>
                  
                  <div className="mt-6 space-y-2">
                    <div className="flex justify-between text-xs font-semibold text-slate-400">
                      <span>Total Mastery Completion</span>
                      <span>{Math.round((completedLessons.length / modulesData.length) * 100)}%</span>
                    </div>
                    <div className="w-full bg-slate-800 h-2 rounded-full overflow-hidden">
                      <div 
                        className="bg-gradient-to-r from-amber-500 to-amber-600 h-full transition-all duration-500"
                        style={{ width: `${(completedLessons.length / modulesData.length) * 100}%` }}
                      ></div>
                    </div>
                  </div>
                </div>

                {/* Daily Latin Maxim */}
                <div className="bg-slate-900/30 border border-slate-900 rounded-2xl p-6 relative overflow-hidden group">
                  <div className="absolute -right-6 -bottom-6 text-slate-800/20 font-serif text-8xl pointer-events-none italic select-none">
                    Lex
                  </div>
                  <h3 className="text-sm font-bold text-slate-400 tracking-wide uppercase flex items-center gap-2">
                    <Globe className="w-4 h-4 text-amber-500" />
                    Daily Latin Maxim
                  </h3>
                  <div className="mt-4">
                    <h4 className="text-lg font-serif italic text-amber-500 font-bold">{currentMaxim.term}</h4>
                    <p className="text-slate-300 text-sm mt-2 leading-relaxed font-sans">{currentMaxim.meaning}</p>
                  </div>
                  <button 
                    onClick={() => {
                      const idx = Math.floor(Math.random() * maxims.length);
                      setCurrentMaxim(maxims[idx]);
                    }}
                    className="text-xs text-slate-400 hover:text-amber-500 mt-4 flex items-center gap-1 font-semibold transition"
                  >
                    <RefreshCw className="w-3 h-3" /> Roll another maxim
                  </button>
                </div>

                {/* Practical Advice Spotlight */}
                <div className="bg-slate-900/30 border border-slate-900 rounded-2xl p-6 flex flex-col justify-between">
                  <div>
                    <h3 className="text-sm font-bold text-slate-400 tracking-wide uppercase flex items-center gap-2">
                      <Info className="w-4 h-4 text-amber-500" />
                      TOLES Examiner Tip
                    </h3>
                    <p className="text-slate-300 text-xs leading-relaxed mt-4">
                      "In modern drafting, replace clumsy legalisms with short, direct language. Avoid using <strong>'hereinafter'</strong>, <strong>'wherefore'</strong>, and redundant word doublets like <strong>'null and void'</strong> (just use 'void')."
                    </p>
                  </div>
                  <div className="mt-4 pt-4 border-t border-slate-900">
                    <p className="text-[11px] text-amber-500/80 font-mono font-semibold">Source: Rosemary Atkins, Solicitor</p>
                  </div>
                </div>

              </div>

              {/* Study Modules Index in Dashboard */}
              <div>
                <h3 className="text-lg font-bold text-slate-200 tracking-tight mb-4">Coursebook Units Index</h3>
                <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
                  {modulesData.map((m) => {
                    const isCompleted = completedLessons.includes(m.id);
                    return (
                      <div 
                        key={m.id}
                        onClick={() => {
                          setSelectedModule(m);
                          setActiveTab('modules');
                        }}
                        className={`p-5 rounded-2xl border transition-all duration-300 cursor-pointer group flex flex-col justify-between h-48 ${
                          isCompleted 
                            ? 'bg-slate-900/40 border-slate-800 hover:border-amber-500/40' 
                            : 'bg-slate-900/20 border-slate-900 hover:border-slate-800'
                        }`}
                      >
                        <div>
                          <div className="flex justify-between items-start mb-3">
                            <div className="bg-slate-950 p-2.5 rounded-lg border border-slate-800 group-hover:border-amber-500/30 text-amber-500 transition-colors">
                              <m.icon className="w-5 h-5" />
                            </div>
                            {isCompleted && (
                              <span className="bg-emerald-500/10 border border-emerald-500/20 text-emerald-400 text-[10px] font-bold px-2 py-0.5 rounded-full">
                                Completed
                              </span>
                            )}
                          </div>
                          <h4 className="font-bold text-sm text-slate-200 group-hover:text-amber-500 transition-colors line-clamp-1">
                            {m.title}
                          </h4>
                          <p className="text-slate-400 text-xs mt-1.5 line-clamp-2">
                            {m.subtitle}
                          </p>
                        </div>
                        
                        <div className="flex items-center text-[11px] font-bold text-amber-500 group-hover:translate-x-1 transition-transform mt-4">
                          <span>Study Guide & Lessons</span>
                          <ChevronRight className="w-3.5 h-3.5 ml-1" />
                        </div>
                      </div>
                    );
                  })}
                </div>
              </div>

            </div>
          )}

          {/* TAB 2: COURSEBOOK MODULES */}
          {activeTab === 'modules' && (
            <div className="space-y-8 animate-fadeIn">
              
              {/* Unit Header selection selector */}
              <div className="flex flex-wrap gap-2 pb-2 border-b border-slate-900">
                {modulesData.map((m) => (
                  <button
                    key={m.id}
                    onClick={() => {
                      setSelectedModule(m);
                      setQuizCompleted(false);
                      setQuizIndex(0);
                    }}
                    className={`px-4 py-2.5 rounded-xl text-xs font-semibold tracking-wide transition-all ${
                      selectedModule.id === m.id 
                        ? 'bg-amber-500 text-slate-950 shadow-md shadow-amber-500/10' 
                        : 'bg-slate-900 text-slate-400 hover:text-slate-200 hover:bg-slate-850'
                    }`}
                  >
                    Unit {m.id}
                  </button>
                ))}
              </div>

              {/* Course Module presentation */}
              <div className="grid grid-cols-1 lg:grid-cols-3 gap-8">
                
                {/* Left part: Goals and Theoretical Concepts */}
                <div className="lg:col-span-2 space-y-6">
                  
                  {/* Summary header */}
                  <div className="bg-slate-900/30 border border-slate-900 p-6 rounded-2xl">
                    <h2 className="text-2xl font-extrabold text-white">{selectedModule.title}</h2>
                    <p className="text-slate-400 text-sm mt-1">{selectedModule.subtitle}</p>
                    
                    <div className="mt-6">
                      <h4 className="text-xs font-bold text-amber-500 tracking-wider uppercase mb-3">Key Learning Goals</h4>
                      <div className="grid grid-cols-1 sm:grid-cols-2 gap-2">
                        {selectedModule.objectives.map((obj, i) => (
                          <div key={i} className="flex items-start gap-2 text-xs text-slate-300">
                            <CheckCircle2 className="w-4 h-4 text-amber-500 shrink-0 mt-0.5" />
                            <span>{obj}</span>
                          </div>
                        ))}
                      </div>
                    </div>
                  </div>

                  {/* Theory parts */}
                  <div className="space-y-6">
                    {selectedModule.theory.map((part, index) => (
                      <div key={index} className="bg-slate-900/10 border border-slate-900/60 rounded-2xl p-6">
                        <h3 className="text-lg font-bold text-slate-200 pb-2 border-b border-slate-900">
                          {part.heading}
                        </h3>
                        {part.content && (
                          <p className="text-slate-300 text-sm mt-4 leading-relaxed">
                            {part.content}
                          </p>
                        )}
                        {part.terms && (
                          <div className="grid grid-cols-1 md:grid-cols-2 gap-4 mt-4">
                            {part.terms.map((t, tid) => (
                              <div key={tid} className="bg-slate-950 p-4 rounded-xl border border-slate-900 hover:border-slate-800 transition-colors">
                                <div className="flex justify-between items-center gap-2">
                                  <h4 className="font-bold text-amber-500 text-sm">{t.term}</h4>
                                  <button 
                                    onClick={() => handlePronounce(t.term)}
                                    className="text-slate-500 hover:text-amber-500 p-1 rounded-lg transition"
                                    title="Speak pronunciation"
                                    disabled={ttsLoading}
                                  >
                                    <Volume2 className="w-4 h-4" />
                                  </button>
                                </div>
                                <p className="text-slate-400 text-xs mt-2 leading-relaxed">
                                  {t.definition}
                                </p>
                              </div>
                            ))}
                          </div>
                        )}
                      </div>
                    ))}
                  </div>

                </div>

                {/* Right side: Practice and Examiner Advice */}
                <div className="space-y-6">
                  
                  {/* Specific Examiner Tip */}
                  <div className="bg-amber-500/5 border border-amber-500/10 p-6 rounded-2xl relative overflow-hidden">
                    <div className="absolute top-0 right-0 w-24 h-24 bg-amber-500/5 rounded-full blur-xl"></div>
                    <div className="flex items-center gap-2 text-amber-500 font-bold text-sm mb-4">
                      <GraduationCap className="w-5 h-5" />
                      <span>Rosemary's Study Advice</span>
                    </div>
                    <p className="text-slate-300 text-xs leading-relaxed font-medium">
                      {selectedModule.tips}
                    </p>
                  </div>

                  {/* Quick Unit Checklist completion trigger */}
                  <div className="bg-slate-900/30 border border-slate-900 p-6 rounded-2xl text-center">
                    <h3 className="text-sm font-bold text-slate-300 mb-2">Ready to test your knowledge?</h3>
                    <p className="text-slate-400 text-xs leading-relaxed mb-6">
                      Assess your understanding of the collocations and vocabulary presented in this unit by entering the TOLES Exam arena.
                    </p>
                    <button 
                      onClick={() => {
                        setActiveTab('quiz');
                        handleResetQuiz();
                      }}
                      className="w-full bg-slate-800 hover:bg-slate-700 border border-slate-700 text-slate-100 font-semibold py-2.5 rounded-xl transition text-xs flex items-center justify-center gap-2"
                    >
                      <Award className="w-4 h-4 text-amber-500" />
                      Enter Unit Quiz
                    </button>
                  </div>

                </div>

              </div>

            </div>
          )}

          {/* TAB 3: INTERACTIVE FLASHCARDS */}
          {activeTab === 'flashcards' && (
            <div className="max-w-2xl mx-auto space-y-8 animate-fadeIn">
              
              <div className="text-center">
                <span className="text-xs font-semibold text-amber-500 tracking-wider uppercase">Active Recall Exercise</span>
                <h2 className="text-2xl font-extrabold text-white mt-1">Legal Vocabulary Flashcards</h2>
                <p className="text-slate-400 text-sm mt-1">Flip card to reveal the definition. Practice pronunciation using legal TTS audio.</p>
              </div>

              {/* Flashcard Component */}
              <div className="relative min-h-[350px] flex items-center justify-center">
                
                <div 
                  onClick={() => setIsFlipped(!isFlipped)}
                  className={`w-full bg-slate-900 border border-slate-800/80 rounded-3xl p-8 md:p-12 shadow-2xl transition-all duration-500 transform cursor-pointer flex flex-col justify-between select-none relative h-80 ${
                    isFlipped ? 'rotate-y-180 border-amber-500/20' : ''
                  }`}
                >
                  {/* Category badge */}
                  <div className="flex justify-between items-center w-full">
                    <span className="bg-slate-950 border border-slate-800 text-[10px] text-slate-400 font-bold px-3 py-1.5 rounded-full">
                      {flashcardsData[flashcardIndex].category}
                    </span>
                    <span className="text-xs text-slate-500 font-bold">
                      {flashcardIndex + 1} / {flashcardsData.length}
                    </span>
                  </div>

                  {/* Main Content */}
                  <div className="text-center my-4">
                    {!isFlipped ? (
                      <div>
                        <h3 className="text-3xl md:text-4xl font-serif text-white tracking-wide font-extrabold">
                          {flashcardsData[flashcardIndex].term}
                        </h3>
                        <p className="text-xs text-slate-500 mt-4 font-semibold animate-pulse">Click card to reveal definition</p>
                      </div>
                    ) : (
                      <div className="space-y-4">
                        <p className="text-slate-200 text-base md:text-lg leading-relaxed font-medium">
                          {flashcardsData[flashcardIndex].definition}
                        </p>
                      </div>
                    )}
                  </div>

                  {/* Actions Bar inside Card */}
                  <div className="flex justify-between items-center w-full pt-4 border-t border-slate-950/60" onClick={(e) => e.stopPropagation()}>
                    <button 
                      onClick={() => handlePronounce(flashcardsData[flashcardIndex].term)}
                      className={`flex items-center gap-1.5 text-xs text-slate-400 hover:text-amber-500 font-bold transition ${ttsLoading ? 'animate-pulse' : ''}`}
                      disabled={ttsLoading}
                    >
                      <Volume2 className="w-4.5 h-4.5 text-amber-500" />
                      <span>{ttsLoading ? 'Speaking...' : '✨ Speak Term'}</span>
                    </button>
                    
                    <button 
                      onClick={() => setIsFlipped(!isFlipped)}
                      className="text-xs font-semibold text-amber-500 hover:text-amber-600"
                    >
                      Flip Card
                    </button>
                  </div>

                </div>

              </div>

              {/* Navigation Controls */}
              <div className="flex justify-between items-center px-4">
                <button 
                  onClick={() => {
                    setIsFlipped(false);
                    setFlashcardIndex(prev => (prev === 0 ? flashcardsData.length - 1 : prev - 1));
                  }}
                  className="bg-slate-900 border border-slate-800 hover:bg-slate-850 text-slate-200 px-5 py-2.5 rounded-xl text-xs font-bold transition flex items-center gap-2"
                >
                  <ChevronLeft className="w-4 h-4" /> Previous
                </button>
                
                <div className="flex items-center gap-1">
                  {flashcardsData.map((_, idx) => (
                    <div 
                      key={idx} 
                      className={`w-2 h-2 rounded-full transition-all duration-300 ${
                        idx === flashcardIndex ? 'bg-amber-500 w-4' : 'bg-slate-800'
                      }`}
                    />
                  ))}
                </div>

                <button 
                  onClick={() => {
                    setIsFlipped(false);
                    setFlashcardIndex(prev => (prev === flashcardsData.length - 1 ? 0 : prev + 1));
                  }}
                  className="bg-amber-500 hover:bg-amber-600 text-slate-950 px-5 py-2.5 rounded-xl text-xs font-bold transition flex items-center gap-2"
                >
                  Next <ArrowRight className="w-4 h-4" />
                </button>
              </div>

            </div>
          )}

          {/* TAB 4: TOLES QUIZ ENGINE */}
          {activeTab === 'quiz' && (
            <div className="max-w-2xl mx-auto space-y-8 animate-fadeIn">
              
              <div className="text-center">
                <span className="text-xs font-semibold text-amber-500 tracking-wider uppercase">Exam Simulator</span>
                <h2 className="text-2xl font-extrabold text-white mt-1">TOLES Multiple-Choice Practice</h2>
                <p className="text-slate-400 text-sm mt-1">Choose between hand-crafted static textbook exercises or a dynamic AI-powered generation arena.</p>
              </div>

              {/* Subtabs for static vs dynamic quiz */}
              <div className="flex justify-center bg-slate-900/40 p-1 rounded-xl border border-slate-900 max-w-sm mx-auto">
                <button
                  onClick={() => setDynamicQuizActive(false)}
                  className={`flex-1 py-2 text-xs font-bold rounded-lg transition-all ${
                    !dynamicQuizActive ? 'bg-amber-500 text-slate-950 shadow-md' : 'text-slate-400 hover:text-slate-200'
                  }`}
                >
                  Standard Questions
                </button>
                <button
                  onClick={() => {
                    setDynamicQuizActive(true);
                    if (!dynamicQuizQuestion) {
                      handleGenerateDynamicQuestion(dynamicQuizTopic);
                    }
                  }}
                  className={`flex-1 py-2 text-xs font-bold rounded-lg transition-all flex items-center justify-center gap-1 ${
                    dynamicQuizActive ? 'bg-amber-500 text-slate-950 shadow-md' : 'text-slate-400 hover:text-slate-200'
                  }`}
                >
                  <span>✨ AI Dynamic Arena</span>
                </button>
              </div>

              {/* STANDARD QUIZ COMPONENT */}
              {!dynamicQuizActive ? (
                !quizCompleted ? (
                  <div className="bg-slate-900/30 border border-slate-900 rounded-3xl p-6 md:p-8 space-y-6">
                    
                    {/* Progress Indicators */}
                    <div className="flex justify-between items-center text-xs text-slate-400 font-bold border-b border-slate-950 pb-4">
                      <span>Question {quizIndex + 1} of {interactiveQuizzes.length}</span>
                      <span className="text-amber-500">Score: {quizScore}</span>
                    </div>

                    {/* Question */}
                    <h3 className="text-lg font-bold text-slate-200 leading-relaxed">
                      {interactiveQuizzes[quizIndex].question}
                    </h3>

                    {/* Options */}
                    <div className="space-y-3 pt-2">
                      {interactiveQuizzes[quizIndex].options.map((opt, idx) => {
                        let btnStyle = "bg-slate-950 border border-slate-900 hover:border-slate-800 text-slate-300";
                        
                        if (selectedAnswer === idx) {
                          btnStyle = "bg-amber-500/10 border-amber-500 text-amber-400";
                        }
                        
                        if (quizSubmitted) {
                          if (idx === interactiveQuizzes[quizIndex].correct) {
                            btnStyle = "bg-emerald-500/10 border-emerald-500 text-emerald-400";
                          } else if (selectedAnswer === idx) {
                            btnStyle = "bg-red-500/10 border-red-500 text-red-400";
                          } else {
                            btnStyle = "bg-slate-950 border-slate-950 opacity-50";
                          }
                        }

                        return (
                          <button
                            key={idx}
                            disabled={quizSubmitted}
                            onClick={() => handleAnswerSelect(idx)}
                            className={`w-full p-4 rounded-xl text-left text-sm font-semibold transition-all flex items-center justify-between ${btnStyle}`}
                          >
                            <span>{opt}</span>
                            {quizSubmitted && idx === interactiveQuizzes[quizIndex].correct && (
                              <CheckCircle2 className="w-5 h-5 text-emerald-400 shrink-0" />
                            )}
                            {quizSubmitted && selectedAnswer === idx && idx !== interactiveQuizzes[quizIndex].correct && (
                              <XCircle className="w-5 h-5 text-red-400 shrink-0" />
                            )}
                          </button>
                        );
                      })}
                    </div>

                    {/* Explanation Block */}
                    {quizSubmitted && (
                      <div className="bg-slate-950 p-5 rounded-xl border border-slate-900 animate-slideUp text-xs leading-relaxed text-slate-400">
                        <strong className="text-slate-200 block mb-1">Feedback:</strong>
                        {interactiveQuizzes[quizIndex].explanation}
                      </div>
                    )}

                    {/* Actions Row */}
                    <div className="flex justify-end gap-3 pt-4 border-t border-slate-950">
                      {!quizSubmitted ? (
                        <button
                          onClick={handleQuizSubmit}
                          disabled={selectedAnswer === null}
                          className={`px-6 py-2.5 rounded-xl font-bold text-xs transition ${
                            selectedAnswer !== null 
                              ? 'bg-amber-500 text-slate-950 hover:bg-amber-600' 
                              : 'bg-slate-800 text-slate-500 cursor-not-allowed'
                          }`}
                        >
                          Submit Answer
                        </button>
                      ) : (
                        <button
                          onClick={handleNextQuiz}
                          className="bg-amber-500 hover:bg-amber-600 text-slate-950 px-6 py-2.5 rounded-xl font-bold text-xs transition flex items-center gap-1.5"
                        >
                          <span>{quizIndex + 1 < interactiveQuizzes.length ? 'Next Question' : 'View Results'}</span>
                          <ArrowRight className="w-4 h-4" />
                        </button>
                      )}
                    </div>

                  </div>
                ) : (
                  <div className="bg-slate-900/30 border border-slate-900 rounded-3xl p-8 text-center space-y-6">
                    <div className="inline-flex p-4 bg-amber-500/10 border border-amber-500/20 text-amber-500 rounded-full">
                      <Award className="w-12 h-12" />
                    </div>
                    
                    <div className="space-y-2">
                      <h3 className="text-2xl font-extrabold text-white">Quiz Completed!</h3>
                      <p className="text-slate-400 text-sm max-w-sm mx-auto">
                        You scored {quizScore} out of {interactiveQuizzes.length} correct in the commercial vocabulary assessment.
                      </p>
                    </div>

                    <div className="text-3xl font-extrabold text-amber-500">
                      {Math.round((quizScore / interactiveQuizzes.length) * 100)}%
                    </div>

                    <div className="flex justify-center gap-3">
                      <button
                        onClick={handleResetQuiz}
                        className="bg-slate-800 hover:bg-slate-700 text-slate-200 px-6 py-3 rounded-xl font-bold text-xs transition flex items-center gap-2"
                      >
                        <RotateCcw className="w-4 h-4" /> Try Again
                      </button>
                      <button
                        onClick={() => setActiveTab('modules')}
                        className="bg-amber-500 hover:bg-amber-600 text-slate-950 px-6 py-3 rounded-xl font-bold text-xs transition flex items-center gap-1.5"
                      >
                        <span>Study Next Module</span>
                        <ArrowRight className="w-4 h-4" />
                      </button>
                    </div>
                  </div>
                )
              ) : (
                /* DYNAMIC AI QUIZ COMPONENT */
                <div className="space-y-6">
                  {/* Topic selection bar */}
                  <div className="bg-slate-900/30 border border-slate-900 p-4 rounded-2xl flex flex-wrap justify-between items-center gap-4">
                    <div className="space-y-1">
                      <span className="text-[10px] uppercase font-bold text-slate-500">Selected Subject</span>
                      <div className="text-sm font-bold text-slate-200">{dynamicQuizTopic}</div>
                    </div>
                    <div className="flex flex-wrap gap-2">
                      {['Contracts & Boilerplate', 'The Law of Tort', 'Banking & Security', 'Civil Procedure'].map((topic) => (
                        <button
                          key={topic}
                          onClick={() => {
                            setDynamicQuizTopic(topic);
                            handleGenerateDynamicQuestion(topic);
                          }}
                          className={`px-3 py-1.5 rounded-lg text-xs font-semibold border transition ${
                            dynamicQuizTopic === topic 
                              ? 'bg-amber-500/20 border-amber-500 text-amber-400' 
                              : 'bg-slate-950 border-slate-900 hover:border-slate-800 text-slate-400'
                          }`}
                        >
                          {topic}
                        </button>
                      ))}
                    </div>
                  </div>

                  {dynamicQuizLoading ? (
                    <div className="bg-slate-900/30 border border-slate-900 rounded-3xl p-16 text-center space-y-4">
                      <RefreshCw className="w-10 h-10 text-amber-500 animate-spin mx-auto" />
                      <div className="font-bold text-slate-200">✨ Constructing Dynamic TOLES Question...</div>
                      <p className="text-xs text-slate-500 max-w-xs mx-auto">Gemini is synthesizing a custom scenario-based fill-in-the-gap or vocabulary exercise based on Atkins and Mason guidelines.</p>
                    </div>
                  ) : dynamicQuizError ? (
                    <div className="bg-red-500/10 border border-red-500/20 rounded-3xl p-8 text-center space-y-4">
                      <XCircle className="w-10 h-10 text-red-500 mx-auto" />
                      <p className="text-xs text-slate-300 font-medium">{dynamicQuizError}</p>
                      <button
                        onClick={() => handleGenerateDynamicQuestion(dynamicQuizTopic)}
                        className="bg-slate-900 hover:bg-slate-850 border border-slate-800 text-slate-200 px-4 py-2 rounded-xl text-xs font-bold"
                      >
                        Retry Generation
                      </button>
                    </div>
                  ) : dynamicQuizQuestion ? (
                    <div className="bg-slate-900/30 border border-slate-900 rounded-3xl p-6 md:p-8 space-y-6 animate-slideUp">
                      
                      <div className="flex justify-between items-center text-xs text-slate-400 font-bold border-b border-slate-950 pb-4">
                        <span className="flex items-center gap-1.5 text-amber-500">
                          <Brain className="w-4 h-4" /> AI Generated Study Goal
                        </span>
                        <span>Total Solved: {dynamicQuizTotal} | Correct: {dynamicQuizScore}</span>
                      </div>

                      {/* AI Question */}
                      <h3 className="text-lg font-bold text-slate-200 leading-relaxed">
                        {dynamicQuizQuestion.question}
                      </h3>

                      {/* Options */}
                      <div className="space-y-3 pt-2">
                        {dynamicQuizQuestion.options.map((opt, idx) => {
                          let btnStyle = "bg-slate-950 border border-slate-900 hover:border-slate-800 text-slate-300";
                          
                          if (dynamicQuizSelected === idx) {
                            btnStyle = "bg-amber-500/10 border-amber-500 text-amber-400";
                          }
                          
                          if (dynamicQuizSubmitted) {
                            if (idx === dynamicQuizQuestion.correctIndex) {
                              btnStyle = "bg-emerald-500/10 border-emerald-500 text-emerald-400";
                            } else if (dynamicQuizSelected === idx) {
                              btnStyle = "bg-red-500/10 border-red-500 text-red-400";
                            } else {
                              btnStyle = "bg-slate-950 border-slate-950 opacity-50";
                            }
                          }

                          return (
                            <button
                              key={idx}
                              disabled={dynamicQuizSubmitted}
                              onClick={() => setDynamicQuizSelected(idx)}
                              className={`w-full p-4 rounded-xl text-left text-sm font-semibold transition-all flex items-center justify-between border ${btnStyle}`}
                            >
                              <span>{opt}</span>
                              {dynamicQuizSubmitted && idx === dynamicQuizQuestion.correctIndex && (
                                <CheckCircle2 className="w-5 h-5 text-emerald-400 shrink-0" />
                              )}
                              {dynamicQuizSubmitted && dynamicQuizSelected === idx && idx !== dynamicQuizQuestion.correctIndex && (
                                <XCircle className="w-5 h-5 text-red-400 shrink-0" />
                              )}
                            </button>
                          );
                        })}
                      </div>

                      {/* Evaluation Statement */}
                      {dynamicQuizSubmitted && (
                        <div className="bg-slate-950 p-5 rounded-xl border border-slate-900 animate-slideUp text-xs leading-relaxed text-slate-400">
                          <strong className="text-slate-200 block mb-1">AI Analytical Breakdown:</strong>
                          {dynamicQuizQuestion.explanation}
                        </div>
                      )}

                      {/* Actions Row */}
                      <div className="flex justify-end gap-3 pt-4 border-t border-slate-950">
                        {!dynamicQuizSubmitted ? (
                          <button
                            onClick={() => {
                              if (dynamicQuizSelected === null) return;
                              setDynamicQuizSubmitted(true);
                              setDynamicQuizTotal(prev => prev + 1);
                              if (dynamicQuizSelected === dynamicQuizQuestion.correctIndex) {
                                setDynamicQuizScore(prev => prev + 1);
                                setXp(prev => prev + 25);
                              }
                            }}
                            disabled={dynamicQuizSelected === null}
                            className={`px-6 py-2.5 rounded-xl font-bold text-xs transition ${
                              dynamicQuizSelected !== null 
                                ? 'bg-amber-500 text-slate-950 hover:bg-amber-600' 
                                : 'bg-slate-800 text-slate-500 cursor-not-allowed'
                            }`}
                          >
                            Submit Answer
                          </button>
                        ) : (
                          <button
                            onClick={() => handleGenerateDynamicQuestion(dynamicQuizTopic)}
                            className="bg-amber-500 hover:bg-amber-600 text-slate-950 px-6 py-2.5 rounded-xl font-bold text-xs transition flex items-center gap-1.5"
                          >
                            <span>✨ Generate New Question</span>
                            <ArrowRight className="w-4 h-4" />
                          </button>
                        )}
                      </div>

                    </div>
                  ) : (
                    <div className="bg-slate-900/30 border border-slate-900 rounded-3xl p-12 text-center">
                      <button
                        onClick={() => handleGenerateDynamicQuestion(dynamicQuizTopic)}
                        className="bg-amber-500 hover:bg-amber-600 text-slate-950 px-6 py-3 rounded-xl font-bold text-xs transition flex items-center gap-2 mx-auto"
                      >
                        <Wand2 className="w-4 h-4" /> ✨ Generate First dynamic Question
                      </button>
                    </div>
                  )}
                </div>
              )}

            </div>
          )}

          {/* TAB 5: COLLOCATION MATCHER */}
          {activeTab === 'collocations' && (
            <div className="max-w-3xl mx-auto space-y-8 animate-fadeIn">
              
              <div className="text-center">
                <span className="text-xs font-semibold text-amber-500 tracking-wider uppercase">Linguistic Precision</span>
                <h2 className="text-2xl font-extrabold text-white mt-1">Collocation Matcher</h2>
                <p className="text-slate-400 text-sm mt-1">
                  TOLES exams emphasize pairing verbs and nouns correctly. Match each verb on the left to its proper commercial object on the right.
                </p>
              </div>

              {/* Matching Board */}
              <div className="bg-slate-900/20 border border-slate-900 rounded-3xl p-6 space-y-6">
                
                <div className="grid grid-cols-1 md:grid-cols-2 gap-8">
                  
                  {/* Left Column (Verbs) */}
                  <div className="space-y-3">
                    <h4 className="text-xs font-bold text-amber-500 tracking-wider uppercase px-2 mb-3">Action Verbs</h4>
                    {matchCollocationsData.map((item) => {
                      const isMatched = matchedPairs.includes(item.matchId);
                      const isSelected = selectedLeft?.id === item.id;
                      
                      return (
                        <button
                          key={item.id}
                          disabled={isMatched}
                          onClick={() => handleLeftClick(item)}
                          className={`w-full p-4 rounded-xl text-left font-semibold text-sm transition-all flex items-center justify-between border ${
                            isMatched 
                              ? 'bg-emerald-500/5 border-emerald-500/20 text-emerald-400 line-through opacity-60' 
                              : isSelected
                                ? 'bg-amber-500/10 border-amber-500 text-amber-400'
                                : 'bg-slate-950 border-slate-900 hover:border-slate-800 text-slate-300'
                          }`}
                        >
                          <span>{item.left}</span>
                          {isMatched && <Check className="w-4 h-4 text-emerald-400" />}
                        </button>
                      );
                    })}
                  </div>

                  {/* Right Column (Objects) */}
                  <div className="space-y-3">
                    <h4 className="text-xs font-bold text-amber-500 tracking-wider uppercase px-2 mb-3">Legal Objects</h4>
                    {/* Shuffle right-hand list or keep standard (shuffled logically by placing elements in different indices) */}
                    {[
                      { id: 3, right: "a duty of care", matchId: "duty" },
                      { id: 1, right: "a binding contract", matchId: "contract" },
                      { id: 5, right: "a breach of agreement", matchId: "breach" },
                      { id: 2, right: "a civil claim", matchId: "claim" },
                      { id: 6, right: "the financial loss", matchId: "loss" },
                      { id: 4, right: "a writ on the defendant", matchId: "writ" }
                    ].map((item) => {
                      const isMatched = matchedPairs.includes(item.matchId);
                      
                      return (
                        <button
                          key={item.id}
                          disabled={isMatched}
                          onClick={() => handleRightClick(item)}
                          className={`w-full p-4 rounded-xl text-left font-semibold text-sm transition-all flex items-center justify-between border ${
                            isMatched 
                              ? 'bg-emerald-500/5 border-emerald-500/20 text-emerald-400 line-through opacity-60' 
                              : 'bg-slate-950 border-slate-900 hover:border-slate-800 text-slate-300'
                          }`}
                        >
                          <span>{item.right}</span>
                          {isMatched && <Check className="w-4 h-4 text-emerald-400" />}
                        </button>
                      );
                    })}
                  </div>

                </div>

                {/* Status Message */}
                {collocationMessage && (
                  <div className="p-4 rounded-xl bg-slate-950 border border-slate-900 text-xs text-center font-medium text-slate-300 animate-slideUp">
                    {collocationMessage}
                  </div>
                )}

                {/* Progress & Reset bar */}
                <div className="flex justify-between items-center pt-4 border-t border-slate-950">
                  <div className="text-xs text-slate-400 font-semibold">
                    Completed Matches: <span className="text-amber-500 font-bold">{matchedPairs.length} / {matchCollocationsData.length}</span>
                  </div>
                  <button
                    onClick={handleResetCollocations}
                    className="text-xs font-semibold text-slate-400 hover:text-amber-500 transition flex items-center gap-1"
                  >
                    <RotateCcw className="w-3.5 h-3.5" /> Reset Board
                  </button>
                </div>

              </div>

            </div>
          )}

          {/* TAB 6: DRAFTING & REGISTER COACH */}
          {activeTab === 'drafting' && (
            <div className="max-w-3xl mx-auto space-y-8 animate-fadeIn">
              
              <div className="text-center">
                <span className="text-xs font-semibold text-amber-500 tracking-wider uppercase">Contractual Register Workshop</span>
                <h2 className="text-2xl font-extrabold text-white mt-1">Contract Drafting & Simplification</h2>
                <p className="text-slate-400 text-sm mt-1">
                  Master Section 5 of TOLES Higher and Advanced. Redraft informal sentences or use our AI Simplifier to dissect dense boilerplate provisions.
                </p>
              </div>

              {/* Subnavigation for drafting features */}
              <div className="flex justify-center bg-slate-900/40 p-1 rounded-xl border border-slate-900 max-w-sm mx-auto">
                <button
                  onClick={() => setDraftingSubTab("challenges")}
                  className={`flex-1 py-2 text-xs font-bold rounded-lg transition-all ${
                    draftingSubTab === "challenges" ? 'bg-amber-500 text-slate-950 shadow-md' : 'text-slate-400 hover:text-slate-200'
                  }`}
                >
                  Drafting Challenges
                </button>
                <button
                  onClick={() => setDraftingSubTab("simplifier")}
                  className={`flex-1 py-2 text-xs font-bold rounded-lg transition-all flex items-center justify-center gap-1 ${
                    draftingSubTab === "simplifier" ? 'bg-amber-500 text-slate-950 shadow-md' : 'text-slate-400 hover:text-slate-200'
                  }`}
                >
                  <span>✨ Legalese Simplifier</span>
                </button>
              </div>

              {draftingSubTab === "challenges" ? (
                /* SECTION 1: STANDARD DRAFTING CHALLENGES */
                <div className="space-y-6">
                  {/* Task Selection */}
                  <div className="flex justify-center gap-2">
                    {draftingPrompts.map((p, idx) => (
                      <button
                        key={p.id}
                        onClick={() => {
                          setCurrentDraftPrompt(p);
                          setDraftInput("");
                          setDraftFeedback("");
                          setDraftScore(null);
                        }}
                        className={`px-4 py-2 rounded-xl text-xs font-bold transition ${
                          currentDraftPrompt.id === p.id 
                            ? 'bg-amber-500 text-slate-950' 
                            : 'bg-slate-900 text-slate-400 hover:text-slate-200'
                        }`}
                      >
                        Challenge {idx + 1}
                      </button>
                    ))}
                  </div>

                  {/* Prompt Card */}
                  <div className="bg-slate-900/30 border border-slate-900 rounded-3xl p-6 space-y-4">
                    <div className="flex items-center gap-2 text-amber-500 text-xs font-bold">
                      <Info className="w-4 h-4" />
                      <span>{currentDraftPrompt.scenario}</span>
                    </div>
                    
                    <div className="bg-slate-950 p-4 rounded-xl border border-slate-900 text-sm text-slate-300 italic font-medium">
                      "{currentDraftPrompt.informal}"
                    </div>

                    {/* Input Area */}
                    <div className="space-y-2">
                      <label className="text-xs font-bold text-slate-400 block">Your Professional Redraft:</label>
                      <textarea
                        rows={4}
                        value={draftInput}
                        onChange={(e) => setDraftInput(e.target.value)}
                        placeholder="Enter your formal legal drafting here... Use clear commercial English."
                        className="w-full bg-slate-950 border border-slate-900 focus:border-amber-500/50 rounded-xl p-4 text-sm text-slate-200 outline-none transition resize-none leading-relaxed"
                      />
                    </div>

                    <div className="flex justify-between items-center gap-3">
                      <div className="text-xs text-slate-500 font-medium">
                        Recommended terms: <strong className="text-slate-400">{currentDraftPrompt.keywords.join(', ')}</strong>
                      </div>
                      <button
                        onClick={handleDraftEvaluation}
                        disabled={!draftInput.trim() || isDraftEvaluating}
                        className="bg-amber-500 hover:bg-amber-600 disabled:bg-slate-850 disabled:text-slate-500 text-slate-950 font-bold px-6 py-2.5 rounded-xl text-xs transition flex items-center gap-2"
                      >
                        {isDraftEvaluating ? (
                          <>
                            <RefreshCw className="w-4 h-4 animate-spin" /> Evaluating...
                          </>
                        ) : (
                          <>
                            <Sparkles className="w-4 h-4" /> ✨ Evaluate Draft
                          </>
                        )}
                      </button>
                    </div>

                  </div>

                  {/* Evaluation Results (Gemini AI feedback) */}
                  {draftFeedback && (
                    <div className="bg-slate-900/40 border border-slate-800 p-6 rounded-3xl space-y-4 animate-slideUp">
                      
                      <div className="flex justify-between items-center pb-4 border-b border-slate-900">
                        <h3 className="font-bold text-slate-200 text-sm flex items-center gap-2">
                          <GraduationCap className="w-5 h-5 text-amber-500" />
                          TOLES Examiner Evaluation Report
                        </h3>
                        
                        {draftScore !== null && (
                          <div className="flex items-center gap-2 bg-slate-950 px-3.5 py-1.5 rounded-xl border border-slate-800">
                            <span className="text-xs text-slate-400 font-bold">Accuracy:</span>
                            <span className="text-sm font-extrabold text-amber-500">{draftScore}%</span>
                          </div>
                        )}
                      </div>

                      <div className="prose prose-invert prose-xs max-w-none text-slate-300 text-xs leading-relaxed space-y-4">
                        {draftFeedback.split('\n').map((line, index) => {
                          if (line.startsWith('###') || line.startsWith('##')) {
                            return <h4 key={index} className="text-sm font-bold text-amber-500 pt-2">{line.replace(/###|##/g, '')}</h4>;
                          }
                          if (line.startsWith('*')) {
                            return <p key={index} className="pl-2 border-l border-amber-500/30 font-medium">{line.replace(/\*/g, '')}</p>;
                          }
                          return <p key={index}>{line}</p>;
                        })}
                      </div>

                    </div>
                  )}
                </div>
              ) : (
                /* SECTION 2: GEMINI POWERED LEGALESE SIMPLIFIER */
                <div className="space-y-6">
                  <div className="bg-slate-900/30 border border-slate-900 rounded-3xl p-6 space-y-4">
                    <div className="flex items-center gap-2 text-amber-500 text-xs font-bold">
                      <Wand2 className="w-4 h-4" />
                      <span>Input complex/archaic boilerplate clause for simplification analysis:</span>
                    </div>

                    {/* Pre-set archaic clauses */}
                    <div className="flex flex-wrap gap-2 pt-1 pb-3">
                      {presetLegaleseClauses.map((clause, index) => (
                        <button
                          key={index}
                          onClick={() => {
                            setLegaleseInput(clause.clause);
                            setSimplifiedOutput("");
                          }}
                          className="bg-slate-950 hover:bg-slate-900 border border-slate-800 hover:border-slate-700 text-slate-400 hover:text-slate-200 text-xs font-semibold px-3 py-1.5 rounded-lg transition"
                        >
                          {clause.title}
                        </button>
                      ))}
                    </div>

                    <div className="space-y-2">
                      <textarea
                        rows={5}
                        value={legaleseInput}
                        onChange={(e) => setLegaleseInput(e.target.value)}
                        placeholder="Paste archaic legalese paragraph here... (e.g., 'WITNESSETH that whereas the party hereto...')"
                        className="w-full bg-slate-950 border border-slate-900 focus:border-amber-500/50 rounded-xl p-4 text-sm text-slate-200 outline-none transition resize-none leading-relaxed font-mono text-xs"
                      />
                    </div>

                    <div className="flex justify-end pt-2">
                      <button
                        onClick={handleSimplifyLegalese}
                        disabled={!legaleseInput.trim() || isSimplifying}
                        className="bg-amber-500 hover:bg-amber-600 disabled:bg-slate-850 disabled:text-slate-500 text-slate-950 font-bold px-6 py-2.5 rounded-xl text-xs transition flex items-center gap-2"
                      >
                        {isSimplifying ? (
                          <>
                            <RefreshCw className="w-4 h-4 animate-spin" /> Simplifying...
                          </>
                        ) : (
                          <>
                            <Sparkles className="w-4 h-4" /> ✨ Simplify Legalese
                          </>
                        )}
                      </button>
                    </div>
                  </div>

                  {simplifiedOutput && (
                    <div className="bg-slate-900/40 border border-slate-800 p-6 rounded-3xl space-y-4 animate-slideUp">
                      <h3 className="font-bold text-slate-200 text-sm flex items-center gap-2 pb-3 border-b border-slate-900">
                        <Brain className="w-5 h-5 text-amber-500" />
                        Plain English Transformation & TOLES Insight
                      </h3>

                      <div className="prose prose-invert prose-xs max-w-none text-slate-300 text-xs leading-relaxed space-y-4">
                        {simplifiedOutput.split('\n').map((line, index) => {
                          if (line.startsWith('###') || line.startsWith('##')) {
                            return <h4 key={index} className="text-sm font-bold text-amber-500 pt-2">{line.replace(/###|##/g, '')}</h4>;
                          }
                          if (line.startsWith('*') || line.startsWith('-')) {
                            return <p key={index} className="pl-2 border-l border-amber-500/30 font-medium">{line.replace(/^[\s*-]+/, '')}</p>;
                          }
                          return <p key={index}>{line}</p>;
                        })}
                      </div>
                    </div>
                  )}
                </div>
              )}

            </div>
          )}

          {/* TAB 7: AI STUDY BUDDY */}
          {activeTab === 'tutor' && (
            <div className="max-w-4xl mx-auto flex flex-col h-[calc(100vh-12rem)] animate-fadeIn">
              
              {/* Tutor Header */}
              <div className="bg-slate-900/30 border border-slate-900 p-4 rounded-t-3xl flex justify-between items-center gap-4 shrink-0">
                <div className="flex items-center gap-3">
                  <div className="bg-amber-500 text-slate-950 p-2 rounded-xl">
                    <Sparkles className="w-5 h-5" />
                  </div>
                  <div>
                    <h2 className="text-sm font-bold text-white">Rosemary Atkins, Solicitor</h2>
                    <p className="text-[10px] text-amber-500 font-bold tracking-wider uppercase">Senior Legal English AI Tutor</p>
                  </div>
                </div>
                
                <div className="text-slate-500 text-xs font-semibold hidden sm:block">
                  Powered by Gemini 2.5 Pro
                </div>
              </div>

              {/* Chat Messages Body */}
              <div className="flex-1 overflow-y-auto p-6 bg-slate-950/40 border-x border-slate-900 space-y-4 flex flex-col min-h-[300px]">
                {messages.map((msg, i) => (
                  <div 
                    key={i} 
                    className={`flex flex-col max-w-[85%] ${
                      msg.role === 'user' ? 'self-end items-end' : 'self-start items-start animate-slideUp'
                    }`}
                  >
                    <span className="text-[10px] text-slate-500 font-bold mb-1 uppercase tracking-wider px-1">
                      {msg.role === 'user' ? 'You' : 'Rosemary'}
                    </span>
                    <div className={`p-4 rounded-2xl text-xs md:text-sm leading-relaxed ${
                      msg.role === 'user' 
                        ? 'bg-amber-500 text-slate-950 font-semibold shadow-md shadow-amber-500/5' 
                        : 'bg-slate-900 border border-slate-850 text-slate-200'
                    }`}>
                      {msg.role === 'assistant' ? (
                        <div className="space-y-2">
                          {msg.text.split('\n').map((para, idx) => (
                            <p key={idx}>{para}</p>
                          ))}
                        </div>
                      ) : (
                        msg.text
                      )}
                    </div>
                  </div>
                ))}
                
                {isChatSending && (
                  <div className="self-start flex flex-col max-w-[85%] animate-pulse">
                    <span className="text-[10px] text-slate-500 font-bold mb-1 uppercase">Rosemary</span>
                    <div className="bg-slate-900 border border-slate-850 p-4 rounded-2xl text-xs text-slate-400 flex items-center gap-2">
                      <RefreshCw className="w-4 h-4 animate-spin text-amber-500" />
                      <span>Counsel is researching statutory definitions... Please wait.</span>
                    </div>
                  </div>
                )}
                
                <div ref={chatEndRef} />
              </div>

              {/* Predefined prompt actions */}
              <div className="p-4 bg-slate-950 border-x border-slate-900 flex flex-wrap gap-2 shrink-0">
                <button
                  disabled={isChatSending}
                  onClick={() => {
                    setChatInput("Can you explain the key difference between a condition and a warranty in commercial contracts?");
                  }}
                  className="bg-slate-900 hover:bg-slate-850 border border-slate-800 text-slate-400 hover:text-slate-200 text-[11px] font-semibold px-3 py-1.5 rounded-lg transition"
                >
                  Condition vs Warranty
                </button>
                <button
                  disabled={isChatSending}
                  onClick={() => {
                    setChatInput("Could you explain the difference between Solicitors and Barristers in English courts?");
                  }}
                  className="bg-slate-900 hover:bg-slate-850 border border-slate-800 text-slate-400 hover:text-slate-200 text-[11px] font-semibold px-3 py-1.5 rounded-lg transition"
                >
                  Solicitors vs Barristers
                </button>
                <button
                  disabled={isChatSending}
                  onClick={() => {
                    setChatInput("What are some essential prepositions to use with 'breach', 'accordance', and 'behalf'?");
                  }}
                  className="bg-slate-900 hover:bg-slate-850 border border-slate-800 text-slate-400 hover:text-slate-200 text-[11px] font-semibold px-3 py-1.5 rounded-lg transition"
                >
                  Key Prepositions
                </button>
              </div>

              {/* Input Footer */}
              <form onSubmit={handleChatSubmit} className="bg-slate-900/30 border border-slate-900 p-4 rounded-b-3xl flex gap-2 shrink-0">
                <input
                  type="text"
                  value={chatInput}
                  onChange={(e) => setChatInput(e.target.value)}
                  placeholder="Ask a legal English question (e.g., 'What does Indemnity mean?')..."
                  className="flex-1 bg-slate-950 border border-slate-900 focus:border-amber-500/50 outline-none rounded-xl px-4 py-3 text-xs md:text-sm text-slate-200 transition"
                  disabled={isChatSending}
                />
                <button
                  type="submit"
                  disabled={!chatInput.trim() || isChatSending}
                  className="bg-amber-500 hover:bg-amber-600 disabled:bg-slate-850 disabled:text-slate-500 text-slate-950 font-bold px-6 py-3 rounded-xl text-xs transition flex items-center gap-1.5"
                >
                  <span>✨ Ask Tutor Rosemary</span>
                  <ArrowRight className="w-4.5 h-4.5" />
                </button>
              </form>

            </div>
          )}

        </main>
      </div>

      {/* Elegant Footer */}
      <footer className="border-t border-slate-900 py-6 px-8 text-center bg-slate-950 shrink-0 text-slate-600 text-xs">
        <p>© {new Date().getFullYear()} Global Legal English Masterclass Study Companion. Inspired by 'The Lawyer's English Language Coursebook'.</p>
        <p className="mt-1">Designed with professional-tier UX elements for TOLES Foundation, Higher & Advanced exam success.</p>
      </footer>

    </div>
  );
}
