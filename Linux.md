# NeoVim
 * Install paq
```Bash
$ git clone https://github.com/savq/paq-nvim.git $HOME/.local/share/nvim/site/pack/paqs/opt/paq-nvim
```

## nvim.lua
 * [init.lua](https://raw.githubusercontent.com/jrziviani/jrziviani.github.io/main/attachments/init.lua)
 * ~/.config/nvim/nvim.lua
```Lua
local set = vim.o                    -- set global options
local buf = vim.bo                   -- set buffer-scoped options
local wnd = vim.wo                   -- set window-scoped options
local cmd = vim.cmd                  -- to call vim commands, like cmd('pwd')
local fn  = vim.fn                   -- to call vim functions

-- PLUGINS --------------------------------------------------------------------
-- ----------------------------------------------------------------------------
-- load the package manager
cmd 'packadd paq-nvim'
local paq = require('paq-nvim').paq
paq {'hoob3rt/lualine.nvim'}
paq {'hrsh7th/nvim-compe'}
paq {'hrsh7th/vim-vsnip'}
paq {'hrsh7th/vim-vsnip-integ'}
paq {'kyazdani42/nvim-web-devicons'}
paq {'mhinz/vim-signify'}
paq {'nvim-lua/popup.nvim'}
paq {'nvim-lua/plenary.nvim'}
paq {'nvim-telescope/telescope.nvim'}
paq {'nvim-treesitter/nvim-treesitter'}
paq {'neovim/nvim-lspconfig'}
paq {'projekt0n/github-nvim-theme'}
paq {'romgrk/barbar.nvim'}
paq {'sindrets/diffview.nvim'}
paq {'tpope/vim-fugitive'}
paq {'savq/paq-nvim', opt = true}

local diffcb = require('diffview.config').diffview_callback
require('diffview').setup {
  diff_binaries = false,    -- Show diffs for binaries
  file_panel = {
    width = 35,
    use_icons = true        -- Requires nvim-web-devicons
  },
  key_bindings = {
    disable_defaults = false,                   -- Disable the default key bindings
    -- The `view` bindings are active in the diff buffers, only when the current
    -- tabpage is a Diffview.
    view = {
      ["<tab>"]     = diffcb("select_next_entry"),  -- Open the diff for the next file 
      ["<s-tab>"]   = diffcb("select_prev_entry"),  -- Open the diff for the previous file
      ["<leader>e"] = diffcb("focus_files"),        -- Bring focus to the files panel
      ["<leader>b"] = diffcb("toggle_files"),       -- Toggle the files panel.
    },
    file_panel = {
      ["j"]             = diffcb("next_entry"),         -- Bring the cursor to the next file entry
      ["<down>"]        = diffcb("next_entry"),
      ["k"]             = diffcb("prev_entry"),         -- Bring the cursor to the previous file entry.
      ["<up>"]          = diffcb("prev_entry"),
      ["<cr>"]          = diffcb("select_entry"),       -- Open the diff for the selected entry.
      ["o"]             = diffcb("select_entry"),
      ["<2-LeftMouse>"] = diffcb("select_entry"),
      ["-"]             = diffcb("toggle_stage_entry"), -- Stage / unstage the selected entry.
      ["S"]             = diffcb("stage_all"),          -- Stage all entries.
      ["U"]             = diffcb("unstage_all"),        -- Unstage all entries.
      ["X"]             = diffcb("restore_entry"),      -- Restore entry to the state on the left side.
      ["R"]             = diffcb("refresh_files"),      -- Update stats and entries in the file list.
      ["<tab>"]         = diffcb("select_next_entry"),
      ["<s-tab>"]       = diffcb("select_prev_entry"),
      ["<leader>e"]     = diffcb("focus_files"),
      ["<leader>b"]     = diffcb("toggle_files"),
    }
  }
}

require('telescope').setup {
}

require('nvim-treesitter.configs').setup {
    highlight = {enable = true}
}

require('lualine').setup {
    options = {
        theme = 'github',
        section_separators = {'', ''},
        component_separators = {'', ''},
        disabled_filetypes = {},
        icons_enabled = true
    },
--  +-------------------------------------------------+
--  | A | B | C                             X | Y | Z |
--  +-------------------------------------------------+
    sections = {
        lualine_a = { {'mode', upper = true} },
        lualine_b = { {'branch', icon = ''} },
        lualine_c = { {'filename', file_status = true} },
        lualine_x = { 'encoding', 'fileformat', 'filetype' },
        lualine_y = { 'progress' },
        lualine_z = { 'location'  },
    },
    inactive_sections = {
        lualine_a = {  },
        lualine_b = {  },
        lualine_c = { 'filename' },
        lualine_x = { 'location' },
        lualine_y = {  },
        lualine_z = {   }
    },
}

-- CONFIGURE LSP --------------------------------------------------------------
-- ----------------------------------------------------------------------------
local nvimlsp = require('lspconfig')

require('compe').setup {
    enabled = true,
    autocomplete = true,
    debug = false,
    min_length = 1,
    preselect = 'enable',
    throttle_time = 80,
    source_timeout = 200,
    resolve_timeout = 800,
    incomplete_delay = 400,
    max_abbr_width = 100,
    max_kind_width = 100,
    max_menu_width = 100,

    documentation = {
        border = { '', '' ,'', ' ', '', '', '', ' ' },
        winhighlight = "NormalFloat:CompeDocumentation,FloatBorder:CompeDocumentationBorder",
        max_width = 120,
        min_width = 60,
        max_height = math.floor(vim.o.lines * 0.3),
        min_height = 1,
    },

    source = {
        path = true,
        buffer = true,
        calc = true,
        nvim_lsp = true,
        nvim_lua = true,
        vsnip = true,
    },
}

local on_attach = function(client, bufnr)
    local function buf_set_keymap(...) vim.api.nvim_buf_set_keymap(bufnr, ...) end
    local function buf_set_option(...) vim.api.nvim_buf_set_option(bufnr, ...) end

    buf_set_option('omnifunc', 'v:lua.vim.lsp.omnifunc')

    local opts = {noremap=true, silent=true}
    local opts_map = {silent=true}
    buf_set_keymap('n', '[n,', '<cmd>lua vim.lsp.diagnostic.goto_prev()<CR>', opts)
    buf_set_keymap('n', ']n;', '<cmd>lua vim.lsp.diagnostic.goto_next()<CR>', opts)
    buf_set_keymap('n', '<space>a', '<cmd>Telescope lsp_code_actions<CR>', opts)
    -- display hover information about the symbol under the cursor
    buf_set_keymap('n', '<F2>', '<cmd>lua vim.lsp.buf.hover()<CR>', opts_map)
    -- jumps to the definition of the symbol under the cursor
    buf_set_keymap('n', '<F3>', '<cmd>Telescope lsp_definitions<CR>', opts_map)
    -- jumps to the definition of the type of the symbol under the cursor 
    buf_set_keymap('n', '<F4>', '<cmd>lua vim.lsp.buf.type_definition()<CR>', opts_map)
    -- jumps to the declaration of the symbol under the cursor
    buf_set_keymap('n', '<F5>', '<cmd>lua vim.lsp.buf.declaration()<CR>', opts_map)
    -- lists all implementations for the symbol under the cursor
    buf_set_keymap('n', '<F6>', '<cmd>Telescope lsp_implementations<CR>', opts_map)
    -- lists all references to the symbol under the cursor
    buf_set_keymap('n', '<F7>', "<cmd>Telescope lsp_references<CR>", opts_map)
    -- renames all references to the symbol under the cursor
    buf_set_keymap('n', '<F8>', '<cmd>lua vim.lsp.buf.rename()<CR>', opts_map)
    -- displays the signature information about the function under the cursor
    buf_set_keymap('n', '<C-k>', '<cmd>lua vim.lsp.buf.signature_help()<CR>', opts)
    buf_set_keymap('n', '<space>s', '<cmd>Telescope lsp_document_symbols<CR>', opts)

    -- formats the current buffer
    if client.resolved_capabilities.document_formatting then
        buf_set_keymap('n', '<space>f', '<cmd>lua vim.lsp.buf.formatting()<CR>', opts)
    elseif client.resolved_capabilities.document_range_formatting then
        buf_set_keymap('n', '<space>f', '<cmd>lua vim.lsp.buf.range_formatting()<CR>', opts)
    end

    -- sent request to server to resolve document highlights for the current position
    if client.resolved_capabilities.document_highlight then
        vim.api.nvim_exec([[
            hi LspReferenceRead cterm=bold ctermbg=red guibg=LightYellow
            hi LspReferenceText cterm=bold ctermbg=red guibg=LightYellow
            hi LspReferenceWrite cterm=bold ctermbg=red guibg=LightYellow
            augroup lsp_document_highlight
                autocmd! * <buffer>
                autocmd CursorHold <buffer> lua vim.lsp.buf.document_highlight()
                autocmd CursorMoved <buffer> lua vim.lsp.buf.clear_references()
            augroup END
        ]], false)
    end
end

local capabilities = vim.lsp.protocol.make_client_capabilities()
capabilities.textDocument.completion.completionItem.snippetSupport = true
capabilities.textDocument.completion.completionItem.resolveSupport = {
    properties = {
        'documentation',
        'detail',
        'additionalTextEdits',
    }
}

local servers = {'clangd', 'pyright', 'bashls', 'gopls', 'tsserver', 'rust_analyzer'}
for _, lsp in ipairs(servers) do
    nvimlsp[lsp].setup {
        on_attach = on_attach,
        capabilities = capabilities
    }
end

cmd 'au TextYankPost * lua vim.highlight.on_yank{}'

set.cscopequickfix = "s-,c-,d-,i-,t-,e-"

-- FUNCTIONS ------------------------------------------------------------------
-- ----------------------------------------------------------------------------
local function map(mode, lhs, rhs, opts)
    local options = {noremap = true}
    if opts then options = vim.tbl_extend('force', options, opts) end
    vim.api.nvim_set_keymap(mode, lhs, rhs, options)
end

local scopes = {o = vim.o, b = vim.bo, w = vim.wo}
local function opt(scope, key, value)
    scopes[scope][key] = value
    if scope ~= 'o' then scopes['o'][key] = value end
end

local termcds = function(str)
    return vim.api.nvim_replace_termcodes(str, true, true, true)
end

-- MIXED SCOPE SETTINGS -------------------------------------------------------
-- ----------------------------------------------------------------------------
-- convert TABs to SPACEs
opt('b', 'expandtab', true)

-- size of an indent
opt('b', 'shiftwidth', 4)

-- number os spaces that a tab counts for
opt('b', 'tabstop', 4)

-- number of spaces that a tab counts for in editing mode
opt('b', 'softtabstop', 4)

-- apply the indentation of current line to the next (<enter>
opt('b', 'autoindent', true)

-- follow the syntax of the code being edited
opt('b', 'smartindent', true)

-- show file numbers
opt('w', 'number', true)

-- signs and numbers in the same column
opt('w', 'signcolumn', 'number')

-- EDITOR CHANGES -------------------------------------------------------------
-- ----------------------------------------------------------------------------
-- inserts blank spaces when TAB in front of a line
set.smarttab = true

-- highlight searches
set.hlsearch = true

-- ignore "insensitive" case if start searching with capital letter
set.smartcase = true

-- start matching patterns while searching is being typed
set.incsearch = true

-- show the effects of a command incrementally
set.inccommand = 'split'

-- don't unload abandoned buffers
set.hidden = true

-- show longest list of command completition
 set.wildmode = 'list:longest'

-- ignore case when completing filenames and directories
set.wildignorecase = true

-- file that matches the pattern are ignored when expanding wildcards
set.wildignore = ".git,*.pyc,*.o,**/tmp/**"

-- quick jump to the matching bracked when editing
set.showmatch = true

-- command lines remebered
set.history = 5000

-- round indent to multiple of shiftwidth
set.shiftround = true

-- behavior of backspace
set.backspace = "indent,eol,start"

-- do not adjust the case of the match base on the text
set.infercase = false

set.updatetime=200

-- matches for insert mode completition
--set.complete = '.,w,b,k'
set.completeopt = "menuone,noselect"
--set.completeopt = 'menu,noinsert,noselect,preview'
--                   ^     ^         ^        ^-- extra info about selected cmd
--                   |     |         +-- dont select a match, user must choose
--                   |     +-- dont insert any text for a match
--                   +-- popup menu to show the possibilities

-- try make messages shorter
set.shortmess = vim.o.shortmess .. 'c'

-- number of screen lines to use for cmd line
set.cmdheight = 2

-- virtualedit lets visual selection choose empty spaces as well
set.virtualedit = "block"

-- GUI ------------------------------------------------------------------------
-- ----------------------------------------------------------------------------
-- set the colorsheme/background
require('github-theme').setup({
    themeStyle = "light"
})

-- use 24-bit color palette
set.termguicolors = true

-- highligh the current line
set.cursorline = true

-- do not wrap long lines
set.wrap = false

-- always show a status line
set.laststatus = 2

-- enhanced mode command line completition
set.wildmenu = true

-- show partial command in the status line
set.showcmd = true

set.lazyredraw = true
set.shell = '/bin/zsh'

-- GENERAL --------------------------------------------------------------------
-- ----------------------------------------------------------------------------
-- add fuzzy to runtime path
set.rtp = set.rtp .. os.getenv("HOME") .. "/.fzf/bin/fzf"

-- do not allow :autocmd shell commands
-- set.secure = true

-- set the filename as titlestring (konsole might display it)
set.title = true

-- when splitting, new windows will be place at right
set.splitright = true

-- don't save backup files
set.backup = false
set.writebackup = false
set.swapfile = false

-- uses a file to remember the undos of a buffer
set.undofile = true
set.undolevels = 1000
set.undodir = os.getenv("HOME") .. "/.cache/nvim/undofile"

-- enables mouse support in all (normal, visual, insert, command) modes
set.mouse='a'

-- gives EOL formats to be tried when starting to edit a new buffer
set.fileformats="unix,dos,mac"

-- list of directories that will be search when using gf, :find, etc...
set.path = set.path .. '**'

-- set file encodings
set.encoding = 'utf-8'
set.fileencoding = set.encoding
set.fileencodings = set.encoding

-- let cursor positioned where there is no actual character
set.virtualedit = 'block'

-- strings to use in 'list' mode or :list
-- set.listchars = 'tab:░░,trail:·,space:·,extends:»,precedes:«,nbsp:⣿'
set.listchars = 'tab:╰─,trail:·,extends:»,precedes:«,nbsp:␣'
set.list = true

-- characters to fill the statuslines and vertical separators
set.fillchars = "stlnc:»,vert:║,fold:·"

-- enable file vim configuration
set.modeline = true

-- parses up to 2 lines of configuration
set.modelines = 2

-- remember information of closed files
set.shada = "!,'50,<50,@50,s10,h"
--           ^  ^   ^   ^   ^  ^-- disable effect of hlsearch when loading shada
--           |  |   |   |   +-- max size of item contents in KiB
--           |  |   |   +-- max number of items in input-line hist. saved
--           |  |   +-- max number of lines saved
--           |  +-- max number of prev. edited files remembered
--           +-- save/restore global vars that start with uppercase letter

-- VIM COMMANDS ---------------------------------------------------------------

-- enable filetype detection
cmd 'filetype plugin indent on'

-- GLOBALS --------------------------------------------------------------------

-- set map leader key
vim.g.mapleader = ","
vim.b.mapleader = vim.g.mapleader

-- MAPS -----------------------------------------------------------------------

local normal_echo = { silent = false, noremap = true }
local silent_echo = { silent = true, noremap = true }
local expr = { silent = true, noremap = false, expr=true }

map('n', '<leader>e', ':e <C-R>=expand("%:p:h") . "/" <CR>', normal_echo)
map('n', '<leader>h', ':<C-u>split<CR>', normal_echo)
map('n', '<leader>v', ':<C-u>vsplit<CR>', normal_echo)
map('n', '<leader>z', ':bp<CR>', normal_echo)
map('n', '<leader>x', ':bn<CR>', normal_echo)
map('n', '<leader>c', ':bw<CR>', normal_echo)
map('n', '<leader><space>', ':noh<CR>', silent_echo)

map('v', 'Y', '"+y', normal_echo)
map('n', '<leader>p', '"+p', normal_echo)
map('i', '<C-p>', '<Esc>"+gpa', normal_echo)

map('n', '<leader>ff', '<cmd>Telescope find_files<cr>', silent_echo)
map('n', '<leader>fg', '<cmd>Telescope live_grep<cr>', silent_echo)
map('n', '<leader>fb', '<cmd>Telescope buffers<cr>', silent_echo)
map('n', '<leader>fh', '<cmd>Telescope help_tags<cr>', silent_echo)
map('n', '<leader>gc', '<cmd>Telescope git_commits<cr>', silent_echo)
map('n', '<leader>gn', '<cmd>Telescope git_bcommits<cr>', silent_echo)
map('n', '<leader>gb', '<cmd>Telescope git_branches<cr>', silent_echo)
map('n', '<leader>gs', '<cmd>Telescope git_status<cr>', silent_echo)
map('n', '<leader>gt', '<cmd>Telescope git_stash<cr>', silent_echo)
map('n', '<leader>gs', '<cmd>Telescope spell_suggest<cr>', silent_echo)

map('i', '<C-Space>', 'compe#complete()', expr)
map('i', '<CR>', 'compe#confirm("<CR>")', expr)
map('i', '<C-e>', 'compe#close("<C-e>")', expr)
map('i', '<C-f>', 'compe#scroll({ "delta": +4 })', expr)
map('i', '<C-d>', 'compe#scroll({ "delta": -4 })', expr)

map('i', '<Tab>', 'v:lua.tab_complete()', expr)
map('s', '<Tab>', 'v:lua.tab_complete()', expr)
map('i', '<S-Tab>', 'v:lua.s_tab_complete()', expr)
map('s', '<S-Tab>', 'v:lua.s_tab_complete()', expr)

local check_back_space = function()
    local col = vim.fn.col('.') - 1
    if col == 0 or vim.fn.getline('.'):sub(col, col):match('%s') then
        return true
    else
        return false
    end
end

_G.tab_complete = function()
    if vim.fn.pumvisible() == 1 then
        return termcds "<C-n>"
    elseif vim.fn['vsnip#available'](1) == 1 then
        return termcds "<Plug>(vsnip-expand-or-jump)"
    elseif check_back_space() then
        return termcds "<Tab>"
    else
        return vim.fn['compe#complete']()
    end
end

_G.s_tab_complete = function()
    if vim.fn.pumvisible() == 1 then
        return termcds "<C-p>"
    --elseif vim.fn['vsnip#jumpable'](-1) == 1 then
    --    return termcds "<Plug>(vsnip-jump-prev)"
    else
        return termcds "<S-Tab>"
    end
end

-- VIM CONFIG ----------------------------------------------------------------
-- ---------------------------------------------------------------------------
vim.api.nvim_command('let bufferline = get(g:, "bufferline", {})')
vim.api.nvim_command('let bufferline.animation = v:false')
vim.api.nvim_command('let bufferline.closable = v:false')
vim.api.nvim_command('let bufferline.icons = v:false')
vim.api.nvim_command('let bufferline.maximum_padding = 1')

vim.api.nvim_exec([[
  autocmd BufReadPost * if line("'\"") >= 1 && line("'\"") <= line("$") && &ft !~# 'commit' | exe "normal! g`\"" | endif
]], false)
```

## init.nvim
 * ~/.config/nvim/init.nvim
```Vim
"
" Resume
"
" ,h        : split horiz.
" ,v        : split vert.
" ,e        : edit command with path of current file
" YY        : yank line to clipboard
" PP        : paste frpm clipboard
" XX        : cut to clipboard
" ,z        : go to next buffer
" ,x        : go to previous buffer
" ,c        : close current buffer
" ,<space>  : clean seach highlight
" ,+        : open folders recursively
" ,-        : close folders recursively
" <space>   : toggle folder under cursor
" F2        : hover
" F3        : definition
" F4        : type definition
" F5        : implementation
" F6        : references
" F7        : rename
" F8        : remove extra empty spaces
" F9        : highligh columns +80cols
" F10       : Undo tree toggle
" F12       : Reload syntax (breaks on long comment sections)

call plug#begin()
Plug 'ayu-theme/ayu-vim'
Plug 'NLKNguyen/papercolor-theme'
Plug 'junegunn/fzf'
Plug 'vim-airline/vim-airline'
Plug 'vim-airline/vim-airline-themes'
Plug 'airblade/vim-gitgutter'
Plug 'tpope/vim-fugitive'
Plug 'mbbill/undotree'
Plug 'vimwiki/vimwiki'
Plug 'neoclide/coc.nvim', {'branch': 'release'}
call plug#end()

"
" General Settings
"
set termguicolors
set nocompatible
set ttyfast
set lazyredraw
set nobackup
set noswapfile
set showcmd
set backspace=indent,eol,start
set shell=/bin/zsh
set hidden
set ruler
set number
set cursorline
set modeline
set modelines=2
set laststatus=2
let mapleader=','

if !isdirectory($HOME.'/.vim/undo')
    call mkdir($HOME.'/.vim/undo', '', 0700)
endif
set undodir=~/.vim/undo
set undofile

"
" GUI Stuff
"
syntax on
colorscheme PaperColor
set background=light
set guioptions=a
set mouse=a
vmap <LeftRelease> "*ygv
syntax sync lines=200

"
" Search
"
set hlsearch
set incsearch
set ignorecase
set smartcase
set inccommand=split

"
" Folding
"
set foldcolumn=2
set foldenable
set foldlevelstart=10
set foldnestmax=10
set foldmethod=syntax

"
" Tabs
"
set tabstop=4
set softtabstop=4
set shiftwidth=4
set expandtab

"
" Files
"
set fileformats=unix,dos,mac
filetype plugin indent on
set path+=**
set rtp+=/home/ziviani/.fzf/bin/fzf
set wildmenu
set encoding=utf-8
set fileencoding=utf-8
set fileencodings=utf-8

set list listchars=tab:⟶\ ,trail:·,extends:>,precedes:<,nbsp:%
set list
let c_space_errors=1
let c_no_trail_space_error=1
let c_no_tab_space_error=1

"
" Airline
"
let g:airline_powerline_fonts=1
"let g:airline_theme="angr"
let g:airline_symbols={}
let g:airline#extensions#tabline#enabled = 1
let g:airline#extensions#tabline#left_alt_sep = '|'

let g:airline_section_error = '%{airline#util#wrap(airline#extensions#coc#get_error(),0)}'
let g:airline_section_warning = '%{airline#util#wrap(airline#extensions#coc#get_warning(),0)}'

"
" Language Servers
"
set noinfercase
set updatetime=300
set completeopt+=menu
set completeopt+=noinsert
set completeopt+=noselect
set completeopt+=preview
set shortmess+=c
set belloff+=ctrlg
set cmdheight=2

if has("patch-8.1.1564")
    set signcolumn=number
else
    set signcolumn=yes
endif

inoremap <silent><expr> <TAB> pumvisible() ? "\<C-n>" :
\ <SID>check_back_space() ? "\<TAB>" :
\ coc#refresh()
inoremap <expr><S-TAB> pumvisible() ?  "\<C-p>" : "\<C-h>"

function! s:check_back_space() abort
  let col = col('.') - 1
  return !col || getline('.')[col - 1]  =~# '\s'
endfunction

inoremap <silent><expr> <c-space> coc#refresh()

inoremap <silent><expr> <cr> pumvisible() ? coc#_select_confirm()
\: "\<C-g>u\<CR>\<c-r>=coc#on_enter()\<CR>"

set statusline^=%{coc#status()}%{get(b:,'coc_current_function','')}

" Highlight the symbol and its references when holding the cursor.
autocmd CursorHold * silent call CocActionAsync('highlight')

if has('nvim-0.4.0') || has('patch-8.2.0750')
  nnoremap <silent><nowait><expr> <C-f> coc#float#has_scroll() ? coc#float#scroll(1) : "\<C-f>"
  nnoremap <silent><nowait><expr> <C-b> coc#float#has_scroll() ? coc#float#scroll(0) : "\<C-b>"
  inoremap <silent><nowait><expr> <C-f> coc#float#has_scroll() ? "\<c-r>=coc#float#scroll(1)\<cr>" : "\<Right>"
  inoremap <silent><nowait><expr> <C-b> coc#float#has_scroll() ? "\<c-r>=coc#float#scroll(0)\<cr>" : "\<Left>"
  vnoremap <silent><nowait><expr> <C-f> coc#float#has_scroll() ? coc#float#scroll(1) : "\<C-f>"
  vnoremap <silent><nowait><expr> <C-b> coc#float#has_scroll() ? coc#float#scroll(0) : "\<C-b>"
endif

"
" Scripts/Maps
"
nmap <silent> [n <Plug>(coc-diagnostic-prev)
nmap <silent> ]n <Plug>(coc-diagnostic-next)
nnoremap <silent><F2> :call CocAction('doHover')<CR>
nmap <silent><F3> <Plug>(coc-definition)
nmap <silent><F4> <Plug>(coc-type-definition)
nmap <silent><F5> <Plug>(coc-implementation)
nmap <silent><F6> <Plug>(coc-references)
nmap <silent><F7> <Plug>(coc-rename)

nnoremap <F10> :UndotreeToggle<CR>
nnoremap <F12> :syntax sync fromstart<CR>

" split horiz.
noremap <leader>h :<C-u>split<CR>
" split vert.
noremap <leader>v :<C-u>vsplit<CR>
" edit command with path of current file
noremap <leader>e :e <C-R>=expand("%:p:h") . "/" <CR>
" yank line to clipboard
noremap YY "+y<CR>
" paste frpm clipboard
noremap PP "+gP<CR>
" cut to clipboard
noremap XX "+x<CR>
" go to next buffer
noremap <leader>z :bp<CR>
" go to previous buffer
noremap <leader>x :bn<CR>
" close current buffer
noremap <leader>c :bw<CR>
" clean seach highlight
nnoremap <silent> <leader><space> :noh<cr>

"" Vmap for maintain Visual Mode after shifting > and <
vmap < <gv
vmap > >gv

let g:vimwiki_list = [{'path': '~/.vim/vimwiki/', 'syntax': 'default'}]

"===================================================================
" remember up to '20 files
" save up to "100 lines
" save last :100 command history
" % saves and restores the buflist
"set viminfo='20,\"100,:100,%,n~/.vim/viminfo

"===================================================================
noremap <leader>+ zC<cr>        " close folders recursively
noremap <leader>- zO<cr>        " open folders recursively
noremap <space> za<cr>          " open/close folder under cursor

" automatically save created folders
augroup AutoSaveFolds
    autocmd!
    autocmd BufWinLeave ?* mkview 1
    autocmd BufWinEnter ?* silent! loadview 1
augroup END

"===================================================================
highlight OverLength ctermbg=red ctermfg=white guibg=#592929
let s:set_overlen = 0
function! ToggleOverlen()
    if s:set_overlen == 0
        let s:set_overlen = 1
        match OverLength /\%81v.\+/
    else
        let s:set_overlen = 0
        match none
    endif
endfunction
nnoremap <F8> :call ToggleOverlen()<CR>

"===================================================================
highlight SpellBad gui=undercurl guisp=red term=underline cterm=underline ctermfg=red

"===================================================================
nnoremap <silent> <F9> :let _s=@/ <Bar> :%s/\s\+$//e <Bar> :let @/=_s <Bar> :nohl <Bar> :unlet _s <CR>

let g:termdebug_use_prompt=1
```

# Binutils
## Commands
* [Must to know](#Must) - `objdump`, `objcopy`
* [Nice to know](#Nice) - `readelf`, `strings`, `nm`, `ar`, `addr2line`

### Must
* `objdump` - examine the assembly in a binary
  * `-d` - disassemble
  * `-C` - demangle names
  * `-S` - mix text source code with assembly
  * `--disassemble=<function>` - disassemble only _function_
  * `--visualize-jumps=color` - graphical art (ASCII) displaying branches
```Shell
$ objdump -d --disassemble=main --visualize-jumps=color test
0000000000401106 <main>:
  401106:                       55                      push   %rbp
  401107:                       48 89 e5                mov    %rsp,%rbp
  40110a:                       c7 45 fc 00 00 00 00    movl   $0x0,-0x4(%rbp)
  401111:                       83 7d fc 03             cmpl   $0x3,-0x4(%rbp)
  401115:          /----------- 74 35                   je     40114c <main+0x46>
  401117:          |            83 7d fc 03             cmpl   $0x3,-0x4(%rbp)
  40111b:       /--|----------- 7f 36                   jg     401153 <main+0x4d>
  40111d:       |  |            83 7d fc 02             cmpl   $0x2,-0x4(%rbp)
  401121:       |  |  /-------- 74 22                   je     401145 <main+0x3f>
  401123:       |  |  |         83 7d fc 02             cmpl   $0x2,-0x4(%rbp)
  401127:       +--|--|-------- 7f 2a                   jg     401153 <main+0x4d>
  401129:       |  |  |         83 7d fc 00             cmpl   $0x0,-0x4(%rbp)
  40112d:       |  |  |     /-- 74 08                   je     401137 <main+0x31>
  40112f:       |  |  |     |   83 7d fc 01             cmpl   $0x1,-0x4(%rbp)
  401133:       |  |  |  /--|-- 74 09                   je     40113e <main+0x38>
  401135:       +--|--|--|--|-- eb 1c                   jmp    401153 <main+0x4d>
  401137:       |  |  |  |  \-> b8 01 00 00 00          mov    $0x1,%eax
  40113c:       |  |  |  |  /-- eb 1b                   jmp    401159 <main+0x53>
  40113e:       |  |  |  \--|-> b8 02 00 00 00          mov    $0x2,%eax
  401143:       |  |  |     +-- eb 14                   jmp    401159 <main+0x53>
  401145:       |  |  \-----|-> b8 03 00 00 00          mov    $0x3,%eax
  40114a:       |  |        +-- eb 0d                   jmp    401159 <main+0x53>
  40114c:       |  \--------|-> b8 04 00 00 00          mov    $0x4,%eax
  401151:       |           +-- eb 06                   jmp    401159 <main+0x53>
  401153:       \-----------|-> 90                      nop
  401154:                   |   b8 00 00 00 00          mov    $0x0,%eax
  401159:                   \-> 5d                      pop    %rbp
  40115a:                       c3                      retq

$ objdump -d --source --disassemble=main --visualize-jumps=color test
0000000000401126 <main>:
#include <stdio.h>

int main(void)
{
  401126:                       55                      push   %rbp
  401127:                       48 89 e5                mov    %rsp,%rbp
  40112a:                       48 83 ec 10             sub    $0x10,%rsp
    int i = 0;
  40112e:                       c7 45 fc 00 00 00 00    movl   $0x0,-0x4(%rbp)
    switch (i) {
  401135:                       83 7d fc 03             cmpl   $0x3,-0x4(%rbp)
  401139:          /----------- 74 44                   je     40117f <main+0x59>
  40113b:          |            83 7d fc 03             cmpl   $0x3,-0x4(%rbp)
  40113f:       /--|----------- 7f 4a                   jg     40118b <main+0x65>
...
```
* `objcopy` - copy and translate object files
  * `-O` - translate the input to output using -O bdfname
    * `objdump test test.bin -O binary`
  * `-I` - input file uses -I bdfname
    * `objdump test.bin test.elf -I binary -O elf64-x86-64`

### Nice
* `readelf` - summaries of sections of an ELF
  * `-S` - list binary and debug sections
  * `-A` - information about the *ABI*
  * `--debug-dump` - print _DWARF_ section (debugging information entries)
* `strings` - displays the strings in a binary
  * `-d` - scan data sections only
  * `-n<number>` - minimum string len
* `nm` - locations and sizes of symbols
  * `-S` - print the size of the symbol
  * `-l` - print the file and line number
```Shell
$ nm merge
0000000000602080 B __bss_start
00000000004008ec t call_gmon_start
0000000000602190 b completed.6744
                 U __cxa_atexit@@GLIBC_2.2.5
0000000000602070 D __data_start
0000000000602070 W data_start
0000000000400910 t deregister_tm_clones
...
$ # find the largest functions
$ nm --size-sort -t dec -l merge
0000000000000001 b completed.6744
0000000000000001 b _ZStL8__ioinit
0000000000000002 T __libc_csu_fini
0000000000000004 R _IO_stdin_used
0000000000000021 t _GLOBAL__sub_I__Z4echoPim
0000000000000028 T _Z3minii     /home/ziviani/estudo/merge.cpp:64
0000000000000044 T _Z4swapRiS_  /home/ziviani/estudo/merge.cpp:26
...
```
  | **type**  | **section** |
  |-----------|-------------|
  | t  T      | text      |
  | r  R      | read only |
  | d  D      | rw        |
  | b  B      | BSS       |
  | U         | undefined |
  | w  W      | weak      |
* `ar` - build and inspect static libraries, example:
```Shell
$ ar rcs lib.a obj1.o obj2.o obj3.o
$ #    ^- add .o files to the archive
$ #   ^-- turn off warning if lib.a needs to be created
$ #  ^--- add index section for faster linking
```
 * `addr2line` - converts addresses to function/line numbers

# Debugging

## Initrd
### Verbose
* edit the file `/etc/default/grub`
* add the following and re-generate grub config:
```Shell
$ vim /etc/default/grub
  GRUB_CMDLINE_LINUX="rd.debug"
$ grub2-mkconfig -o /boot/grub2/grub.cfg
```

### Block driver loading
* edit file `/etc/modprobe.d/50-blacklist.conf`, example:
```Shell
$ vim /etc/modprobe.d/50-blacklist.conf
  blacklist qemu_fw_cfg
$ mkinird
```

### Kmemleak
* `CONFIG_DEBUG_KMEMLEAK` must be enabled (not default)
* https://www.kernel.org/doc/html/v4.10/dev-tools/kmemleak.html
```
$ cat /sys/kernel/debug/kmemleak
```

### Dynamic Debug
* `CONFIG_DYNAMIC_DEBUG` must be enabled (default)
* https://www.kernel.org/doc/html/v4.10/admin-guide/dynamic-debug-howto.html
```Shell
$ # list available functions
$ cat /sys/kernel/debug/dynamic_debug/control
$ # enable the desired ones
$ echo "file drivers/vhost/net.c +p; file drivers/vhost/vhost.c +p; file drivers/virtio/virtio_ring.c +p" > /sys/kernel/debug/dynamic_debug/control
$ dmesg -w
```

### Fast boot with KEXEC
* basic workflow to build/load kernel
```Shell
$ rm -fr /home/debug/boot
$ mkdir /home/debug/boot
$ cd /home/debug/linux
$ export INSTALL_PATH=/home/debug/boot
$ make menuconfig && make -j$(nproc) && make -j$(nproc) modules_install && make -j$(nproc) install
$ cd /home/jose.ziviani/boot
$ kexec -l vmlinuz-myversion --initrd=initrd-myversion --reuse-cmdline
$ systemctl kexec
```

# Development
## Initial Setup
* SSH Agent
```Shell
$ cat ~/.config/plasma-workspace/env/ssh-agent.sh
```
```Shell
#!/bin/sh
[[ -z "$SSH_AUTH_SOCK" ]] && eval "$(ssh-agent -s)"}}}
 {{{#!highlight console
$ cat ~/.config/autostart-scripts/ssh-add.sh}}}
 {{{#!highlight shell
#!/bin/sh
export SSH_ASKPASS=/usr/libexec/ssh/ksshaskpass
/usr/bin/ssh-add </dev/null
```
## Fedora general development
```Shell
$ dnf groupinstall -y "Development Tools" && dnf install -y vim tmux tar gdb gcc-c++ cups-devel
```
* for OPENJDK only:
```Shell
$ dnf install -y libXtst-devel libXt-devel libXrender-devel libXrandr-devel libXi-devel fontconfig-devel alsa-lib-devel
```

# General
## Default GRUB entry
```Shell
$ grep gnulinux /boot/grub2/grub.cfg
menuentry 'SLES 15-SP2'  --class sles --class gnu-linux --class gnu --class os $menuentry_id_option 'gnulinux-simple-66b90b3c-dcbd-4e19-a543-ad36975443a6' {
  submenu 'Advanced options for SLES 15-SP2' --hotkey=1 $menuentry_id_option 'gnulinux-advanced-66b90b3c-dcbd-4e19-a543-ad36975443a6' {
  ...
  menuentry 'SLES 15-SP2, with Linux 5.3.18-1.g1ac05ea-default'  --class sles --class gnu-linux --class gnu --class os $menuentry_id_option 'gnulinux-5.3.18-1.g1ac05ea-default-advanced-66b90b3c-dcbd-4e19-a543-ad36975443a6'
  ...
$ # PATTERN: SUBMENU($menuentry_id_option)>MENUENTRY($menuentry_id_option)
$ vim /etc/default/grub
GRUB_DEFAULT="gnulinux-advanced-66b90b3c-dcbd-4e19-a543-ad36975443a6>gnulinux-5.3.18-1.g1ac05ea-default-advanced-66b90b3c-dcbd-4e19-a543-ad36975443a6"
$ grub2-mkconfig -o /boot/grub2/grub.cfg
```

## KEXEC
```Shell
$ kexec -l /boot/vmlinuz --initrd=/boot/initrd --reuse-cmdline
$ systemctl kexec
```

# Initrd
## Extract
* [Extract InitRD](#Extract-Initrd)

# Shell
## SSH
### Copy files and folders
```Shell
$ ssh user@host "tar -zcvf - /path/to/dir" | tar -zxvf -
$ tar zcvf - /path/to/dir | ssh user@host "cd ~; tar zxvf -"
```

### Tunnel
* http://serversforhackers.com/editions/2014/07/01/ssh-tricks/
* The following command opens (local) port `3307`. Any request to `localhost:3307` will be directed to `username@hostname`, which will redirect it to `localhost(at hostname's view):3306`.
```Shell
$ ssh -L 3307:localhost:3306 username@hostname
```
* Examples:
```Shell
$ sudo ssh -L 2050:192.168.0.10:22 -N -f -l ziviani host
                                    ^  ^  ^-- host username (ziviani)
                                    |  +----- run in background
                                    +-------- don't execute any command, only port redirection
```
* The following command will run in the server to open the port `9000`. Any request to server:9000 will be redirected to `localhost(server's view):8001`
```Shell
$ ssh -R 9000:localhost:8001 username@hostname
```

### Proxy (SOCKS)
* Run the following command and configure the **browser** to `localhost 8080`
```Shell
$ ssh -D 8080 user@host
```

### Mount directories locally
```Shell
$ sshfs server:/home/user /mnt -o idmap=user
```

### G|VIM
```Shell
$ vim scp://server/home/user/file.txt
```

### X11 Forwarding
* Not recommended, but...
* https://wiki.archlinux.org/index.php/Secure_Shell
* Install xorg-xauth
```Shell
$ yum install xorg-x11-xauth
```
* Configure `/etc/ssh/sshd_config`
```Shell
$ cat /etc/ssh/sshd_config
...
AllowTcpForwarding yes
X11Forwarding yes
X11DisplayOffset 10
X11UseLocalhost yes
...
$ sudo systemctl restart sshd
```
* SSH to server
```Shell
$ ssh -c arcfour,blowfish-cbc -YC user@server
```

## Change Hostname
```Shell
$ hostname NAME
$ sysctl kernel.hostname=NAME
$ echo NAME > /etc/hostname
```

## Extract crt and key from p12
```Shell
$ openssl pkcs12 -in cert.p12 -out cert.key -nocerts -nodes
$ openssl pkcs12 -in cert.p12 -out cert.crt -clcerts -nokeys
```

## Extract RSS from Feedly
```Shell
$ cat toread.txt | grep href | grep data-title | sed -E 's/.*data-title="(.+)" data-url="([a-zA-Z0-9_\/:%.?&;+=#~-]+)".*/\1\t\2/g' | uniq > bookmark.txt
```

## GNOME Keyring
```Shell
$ sudo vim /etc/pam.d/common-session
session optional    pam_gnome_keyring.so auto_start

$ cat /etc/pam.d/common-password
password	optional	pam_gnome_keyring.so
```

## Enable swap with crypto swap
* https://help.ubuntu.com/community/EnableHibernateWithEncryptedSwap

## Hibernate
* systemd took this job, but...anyway...
```Shell
$ cat /sys/power/state
mem disk
$ echo -n mem > /sys/power/state  # suspend to ram
$ echo -n disk > /sys/power/state  # suspend to disk
```

## Add new UDEV rule
```Shell
$ cat /etc/udev/rules.d/99-auto-backup.rules
  1 KERNEL=="sd?2", SUBSYSTEM=="block", ATTRS{idVendor}=="0bc2", \
  2     ATTRS{idProduct}=="2332", ATTRS{serial}=="2GHC0AZT", \
  3     ATTRS{manufacturer}=="Seagate", SYMLINK+="backup", \
  4     RUN+="/bin/mount /dev/backup /backup"
```
* Everytime a block device with `idvendor 0bc2`, `idproduct 2332`, `serial 2GHC0AZT`, from `Seagate` is recognized, Linux creates nodes `/dev/sdX2` and `/dev/backup`, and mount it in `/backup`.
* `'udevadm info -a -p $(udevadm info -q path -n /dev/disk/by-uuid/d7611669-fdcb-4966-87a4-6a7ba6b061e5)'`
```Shell
$ sudo service udev restart
```

## Extract Initrd
```Shell
$ gzip -dc initrd.img | cpio -i
$ xz -dc initrd.img | cpio -i
```

## Get Timezone
```Shell
$ find /usr/share/zoneinfo -type f -exec md5sum '{}' + | grep $(md5sum /etc/localtime | cut -f1 -d' ')
```

## RIP CD ...old stuff
```Shell
$ cd /tmp
$ abcde -a cddb,read,encode,tag,move,playlist,clean -d /dev/sr0 -o mp3 -V -x
```

## PIPE Progress bar
```Shell
$ pv -tpreb /dev/urandom | sudo dd of=/dev/sdb1 bs=128M
3,11GB 0:03:52 [13,5MB/s] [                                                        <=>                                ]
$ pv file | gzip > file.gz
$ tar -cf - . | pv -s $(du -sb . | awk '{print $1}') | gzip > out.tgz
```
* http://blog.urfix.com/9-tricks-pv-pipe-viewer/
1. Simulate typing
```Shell
$ # this will output 10 chars per second
$ echo "You can simulate on-screen typing just like in the movies" | pv -qL 10
```

2. Monitor the progress of a command
```Shell
$ pv access.log | gzip > access.log.gz
```
  * Pipe viewer is a terminal-based tool for monitoring the progress of data through a pipeline. It can be inserted into any normal pipeline between two processes to give a visual indication of how quickly data is passing through, how long it has taken, how near to completion it is, and an estimate of how long it will be until completion.

3. live ssh network throughput test
```Shell
$ yes | pv | ssh $host "cat > /dev/null"
```
  * connects to host via ssh and displays the live transfer speed, directing all transferred data to /dev/null

4. copy working directory and compress it on-the-fly while showing progress
```Shell
$ tar -cf - . | pv -s $(du -sb . | awk '{print $1}') | gzip > out.tgz
```
  * What happens here is we tell tar to create `-c` an archive of all files in current dir `.` (recursively) and output the data to stdout `-f -`. Next we specify the size `-s` to pv of all files in current dir. The `du -sb . | awk ?{print $1}?` returns number of bytes in current dir, and it gets fed as `-s` parameter to pv. Next we gzip the whole content and output the result to out.tgz file. This way “pv” knows how much data is still left to be processed and shows us that it will take yet another 4 mins 49 secs to finish.

5. Copy a file using pv and watch its progress
```Shell
$ pv sourcefile > destfile
```
  * pv allows a user to see the progress of data through a pipeline, by giving information such as time elapsed, percentage completed (with progress bar), current throughput rate, total data transferred, and ETA. (man pv)

7. Another live ssh network throughput test
```Shell
$ pv /dev/zero|ssh $host 'cat > /dev/null'
```
  * connects to host via ssh and displays the live transfer speed, directing all transferred data to `/dev/null`

8. dd with progress bar and statistics
```Shell
$ sudo dd if=/dev/sdc bs=4096 | pv -s 2G | sudo dd bs=4096 of=~/USB_BLACK_BACKUP.IMG
```
  * This command utilizes `pv` to show dd’s progress. Notes on use with dd:
    * dd block size `bs=…` is a widely debated command-line switch and should usually be between 1024 and 4096. You won’t see much performance improvements beyond 4096, but regardless of the block size, dd will transfer every bit of data.
    * pv’s switch, `-s` should be as close to the size of the data source as possible.
    * dd’s out file, `of=…` can be anything as the data within that file are the same regardless of the filename / extension.

9. [re]verify a disc with very friendly output
```Shell
$ dd if=/dev/cdrom | pv -s 700m | md5sum | tee test.md5
```
  * [re]verify those burned CD’s early and often – better safe than sorry - at a bare minimum you need the good old `dd` and `md5sum` commands, but why not throw in a super “user-friendly” progress gauge with the `pv` command - adjust the “-s” “size” argument to your needs – 700 MB in this case, and capture that checksum in a “test.md5″ file with `tee` – just in-case for near-future reference.
  * **uber-bonus** ability – positively identify those unlabeled mystery discs - for extra credit, what disc was used for this sample output?

10. time how fast the computer reads from /dev/zero
```Shell
$ pv /dev/zero > /dev/null
my stats 217GB 0:00:38 [4,36GB/s]
```

# Tracing
## Enable kernel tracing
```Shell
$ echo 1 > /sys/kernel/debug/tracing/events/kvm_hv/enable
$ cat /sys/kernel/debug/tracing/trace_pipe
```

## EEH Injection
```Shell
$ # HOST
$ echo 0x8000000000000000 > /sys/kernel/debug/powerpc/PCI0002/err_injct_inboundA
$ # GUEST
$ lspci -vv
$ # HOST
$ echo 0 > /sys/kernel/debug/powerpc/PCI0002/err_injct_inboundA
```
* **coletar dmesg no guest**

## Kernel Log configs
* Don't print system logs in stderr
```Shell
$ sysctl kernel.printk
kernel.printk = 4	4	1	7
$ sysctl kernel.printk = 3 4 1 7
$ cat /usr/lib/sysctl.d/00-system.conf
...
kernel.printk = 3 4 1 7
```

## strace
* useful parameters
```Shell
$ strace ./program
$ strace -p <pid>
$ strace -f -p <pid>
          ^-- strace child processes
$ strace -o output.log ./program
$ strace -o output.log -ff ./program
                        ^-- create output.log.pid (for each child)
$ strace -e trace=open,stat,... ./program
$ strace -e trace=/regex
          ^-- trace only the specified syscall
$ strace -e trace=!open...
                  ^-- trace all but open
$ strace -e kvm=vcpu # print the exit reason of a KVM vcpu
```
* Use `-c` to print count time, calls and errors (not compatible with `-f`/`-ff`)

# Tunning
## CPU Power
* cpupower is found on `kernel-tools` package
```Shell
$ cpupower frequency-set -g performance -u 3.8Ghz -d 3.8Ghz
```

## Process scheduling
### Nice
```Shell
$ nice -20 ./application
```

## Tunables
* `/proc/sys/kernel/sched_min_granularity_ns`: set **LOWER** for latency sensitive tasks or **HIGHER** for compute-bound/throughput oriented workloads
* `/proc/sys/kernel/sched_migration_cost_ns`: specifies the amount of time after the last executions that a task is considered to be a "_cache hot_" in migration decisions. Increasing this value reduces task migrations.
* `/proc/sys/kernel/sched_wakeup_granularity_ns`: Incresing this value reduces the wake-up preemption, reducing disturbance of compute bound tasks. Lowering it improves wake-up latency and throughput for latency critical tasks.

## References
* https://documentation.suse.com/sles/15-SP1/html/SLES-all/cha-tuning-taskscheduler.html
* https://access.redhat.com/sites/default/files/attachments/201501-perf-brief-low-latency-tuning-rhel7-v1.1.pdf

# Packaging
## RPM
* List RPM files
```Shell
$ rpm -qpl pacote.rpm
```
* What package does this file belong to?
```Shell
$ rpm -qf /path/to/file
```
* Display the package scripts
```
$ rpm -qp --scripts pacote.rpm
```
* List all packages that ships a file
```Shell
$ for file in *.rpm
> do rpm -qlp $file | grep "/etc/selinux/config" > /dev/null 2>&1
> [ "$?" -eq "0" ] && echo $file
> done
```

# Networking
## tcpdump
* Capture packets
```Shell
$ tcpdump -i br2 -nn -w packets.pcap
           ^      ^   ^- save to file
           |      +----- don't resolve/convert addresses and port numbers
           +------------ network interface to listen

$ tcpdump -r packets.pcap
           ^------------ read the pcap file saved
```

## tcpreplay
* Download (if not in package repo): https://tcpreplay.appneta.com/wiki/installation.html#downloads
```Shell
$ tcpreplay -i br2 -l 10 packets.pcap
             ^      ^    ^- pcap saved by tcpdump
             |      +------ repeat the replay N times (loop)
             +------------- network interface

$ tcpreplay -t -K -i br2 packets.pcap
             ^  ^- cache pcap file to avoid disk reads
             +---- fastest speed possible (default replicates captured packets)
```

## VNC by SSH tunnel
* Remote
```Shell
$ vncserver -xstartup /usr/bin/xterm
```
* Local (terminal 1)
```Shell
$ scp <ip>:~/.vnc/passwd ~/.vnc
$ ssh -L 5901:localhost:5901 -l <user> <ip>
```
* Local (terminal 2)
```Shell
$ vncviewer -SecurityTypes VncAuth -passwd /home/ziviani/.vnc/passwd localhost:1
```

## Removing TAP device
```Shell
$ ip tuntap list
virbr0-nic: tap UNKNOWN_FLAGS:800
tap_0_13E2: tap UNKNOWN_FLAGS:800

$ ip tuntap del mode tap tap_0_13E2
```

### Finding process locking the device
* It's not possible to remove a TAP device if something is currently using it.
```Shell
$ ip tuntap del mode tap tap_0_13E2
ioctl(TUNSETIFF): Device or resource busy

$ find /proc/*/fdinfo/* | xargs grep -s 13E2
find: '/proc/17278/fdinfo/255': No such file or directory
find: '/proc/self/fdinfo/255': No such file or directory
find: '/proc/thread-self/fdinfo/255': No such file or directory
/proc/12609/fdinfo/3:iff: tap_0_13E2

$ ps -efa | grep 12609
...
$ kill 12609

$ ip tuntap del mode tap tap_0_13E2
```

# Mutt
## Aliases
* `a` - create alias from message sender

## Commands
* Following commands can be applied to tagged messages

| **Command** | **Description**              |
|-------------|------------------------------|
| w           | Set flag **(D,N,O,r,*,!)**   |
| W           | Clear flag **(D,N,O,r,*,!)** |
| d           | Delete messages              |
| u           | Undelete message             |
| s           | Save messages                |
| C           | Copy message                 |

* Independent commands
  * `<esc>-v` - collapse/uncollapse thread
  * `<esc>-<shift>-v` - collapse/uncollapse *all* threads
  * `<shift>-d` - delete messages following pattern
  * `<ctrl>-d` - delete messages in thread
  * `<shift>-u` - undelete messages following pattern
  * `<ctrl>-u` - undelete messages in thread
  * `o` - sort messages
  * `<shift>-o` - reverse sort messages
  * `@` - show sender's email

## Tagging
* `<shift>-t` to tag messages using patterns
* `<ctrl>-t` to un-tag messages using petterns

|**Pattern**     | **Description**      |
|----------------|----------------------|
| ~A             | all messages         |
| ~D             | deleted messages     |
| ~N             | new messages         |
| ~O             | old messages         |
| ~R             | read messages        |
| ~U             | unread messages      |
| ~=             | duplicated messages  |
| ~r [min]-[max] | date range pattern   |

* `;<command>` to apply an action to all tagged messages

|**Flags**       | **Description**  |
|----------------|------------------|
| D              | Delete           |
| N              | New              |
| O              | Old              |
| r              | replied          |
| *              | tag              |
| !              | flagged          |

## Muttrc
* [muttrc](https://raw.githubusercontent.com/jrziviani/jrziviani.github.io/main/attachments/muttrc)
* [mutt colorscheme](https://raw.githubusercontent.com/jrziviani/jrziviani.github.io/main/attachments/zivilight.mutt)

## muttboxes
* Muttboxes file basically follow the scheme: ```mailboxes /home/user/.mutt/boxes/Inbox /home/user/.mutt/boxes/Sent ... ```
* But this can be get dinamically, like: ```mailboxes `find ~/.imap/znet -type d -name cur -not -empty -printf '%h '` ```

## OfflineImap
* offlineimap is tied to Python2, so newer distros are not shipping it by default (Python3)

## MBsync
* MBSync replaces offlineimap.
* [mbsyncrc config file](https://raw.githubusercontent.com/jrziviani/jrziviani.github.io/main/attachments/.mbsyncrc)

## SystemD services
* Need the following files to check my e-mail automatically.
```Shell
$ cd ~/.config/systemd/user
$ ls
default.target.wants  mbsync.service  mbsync.service.timer  mu.service  mu.service.timer
```
* [mbsync.service](https://raw.githubusercontent.com/jrziviani/jrziviani.github.io/main/attachments/mbsync.service)
* [mbsync.service.timer](https://raw.githubusercontent.com/jrziviani/jrziviani.github.io/main/attachments/mbsync.service.timer)
* [mu.service](https://raw.githubusercontent.com/jrziviani/jrziviani.github.io/main/attachments/mu.service)
* [mu.service.timer](https://raw.githubusercontent.com/jrziviani/jrziviani.github.io/main/attachments/mu.service.timer)

* **mu** command can be found in `maildir-utils` package
* **mbsync** command can be found in `isync` package
