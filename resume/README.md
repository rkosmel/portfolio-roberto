# Currículo
 
 Este diretório mantém versões do currículo como fontes versionadas e PDFs prontos:
 - JSON Resume (PT/EN): `./json/`
 - LaTeX (PT/EN): `./latex/`
 - PDFs: `./pdf/`
 - Carta de apresentação (PT/EN): `./cover-letter/`
 
 O fluxo recomendado para candidaturas é **enviar um PDF** e manter o conteúdo fonte (JSON/LaTeX) versionado para atualizações rápidas.
 
 O JSON é a versão mais completa. O LaTeX é o recorte de uma página que vira o PDF: deixa de fora itens do JSON e só ele tem a seção Atividades.
 
 ## Gerar os PDFs
 Os PDFs saem do LaTeX com o `pdflatex`. A partir desta pasta:
 
 ```
 pdflatex -output-directory=pdf latex/roberto-kosmel-cv-pt.tex
 pdflatex -output-directory=pdf latex/roberto-kosmel-cv-en.tex
 ```
 
 Depois, confira se cada PDF continua com uma página só. Os arquivos auxiliares (`.aux`, `.log`, `.out`) já estão no `.gitignore`.
 
 ## Exportação (opcional)
 Caso você queira gerar uma versão em HTML/PDF a partir do JSON, use um renderer compatível do ecossistema JSON Resume (por exemplo, `resume-cli` + um tema).
