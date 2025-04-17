# Version:2021-11-25
# Makefile LaTeX-PDF

PROJECT:=LinearAlgebra

BUILD_DIR:=build

OUTPUT:=${BUILD_DIR}/${PROJECT}.pdf

FLAGS:=-xelatex -synctex=1 -interaction=nonstopmode -file-line-error -output-directory=${BUILD_DIR}

TEXS:=\
	lib/LaTeXHead.tex \
	lib/ExtensionTable.tex\
	lib/ExtensionFigure.tex\
	lib/ExtensionMathSymb.tex\
	lib/ExtensionMathEnv.tex\
	local/LocalPackage.tex \
	local/LocalCommand.tex \
	${PROJECT}.tex \
	Chapter01.tex \
	Chapter01A.tex \
	Chapter01B.tex \
	Chapter01C.tex \
	Chapter01D.tex \
	Chapter01E.tex \
	Chapter02.tex \
	Chapter02A.tex \
	Chapter02B.tex \
	Chapter02C.tex \
	Chapter02D.tex \
	Chapter03.tex \
	Chapter03A.tex

default: ${BUILD_DIR} ${OUTPUT}
	@echo Makefile: Done!

${OUTPUT}: ${TEXS}
	latexmk ${FLAGS} ${PROJECT}.tex 

${BUILD_DIR}:
	mkdir -p ${BUILD_DIR}

run:default
	start ${OUTPUT}

clean:
	rm ${BUILD_DIR}/${PROJECT}.*

output:
	@echo ${OUTPUT}