# frozen_string_literal: true

# SPDX-License-Identifier: MIT

require "rake/testtask"

Rake::TestTask.new(:test) do |task|
  task.libs << "lib" << "test"
  task.test_files = FileList["test/test_*.rb"]
  task.warning = false
end

task default: :test
