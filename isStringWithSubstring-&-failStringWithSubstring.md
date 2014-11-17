[StringWithSubstringTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/strings/StringWithSubstringTest.java):

	// 3rd - normal cases
	
	@Test
	public void testStringNullWithNullSubstringNoFail() {
		String referenceA = null;
		String substring = null;
		{
			if(checker.isStringWithSubstring(this, referenceA, substring))
			{
				failer.failStringWithSubstring(this, "referenceA");
			}
		}
		assertTrue("Expected referenceA & substring to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test
	public void testStringEmptyWithNullSubstringNoFail() {
		String referenceA = "";
		String substring = null;
		{
			if(checker.isStringWithSubstring(this, referenceA, substring))
			{
				failer.failStringWithSubstring(this, "referenceA");
			}
		}
		assertTrue("Expected referenceA & substring to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test
	public void testStringNonEmptyWithNullSubstringNoFail() {
		String referenceA = "okay";
		String substring = null;
		{
			if(checker.isStringWithSubstring(this, referenceA, substring))
			{
				failer.failStringWithSubstring(this, "referenceA");
			}
		}
		assertTrue("Expected referenceA & substring to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	
	@Test
	public void testStringNullWithEmptySubstringNoFail() {
		String referenceA = null;
		String substring = "";
		{
			if(checker.isStringWithSubstring(this, referenceA, substring))
			{
				failer.failStringWithSubstring(this, "referenceA");
			}
		}
		assertTrue("Expected referenceA & substring to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test(expected=FailFastException.class)
	public void testStringEmptyWithEmptySubstringFail() {
		String referenceA = "";
		String substring = "";
		try
		{
			if(checker.isStringWithSubstring(this, referenceA, substring))
			{
				failer.failStringWithSubstring(this, "referenceA");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}
	
	@Test(expected=FailFastException.class)
	public void testStringNonEmptyWithEmptySubstringFail() {
		String referenceA = "okay";
		String substring = "";
		try
		{
			if(checker.isStringWithSubstring(this, referenceA, substring))
			{
				failer.failStringWithSubstring(this, "referenceA");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}
	
	@Test
	public void testStringNonEmptyWithNonMatchingSubstringNoFail() {
		String referenceA = "okay";
		String substring = "xyz";
		{
			if(checker.isStringWithSubstring(this, referenceA, substring))
			{
				failer.failStringWithSubstring(this, "referenceA");
			}
		}
		assertTrue("Expected referenceA & substring to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test(expected=FailFastException.class)
	public void testStringNonEmptyWithMatchingPrefixFail() {
		String referenceA = "okay";
		String substring = "ok";
		try
		{
			if(checker.isStringWithSubstring(this, referenceA, substring))
			{
				failer.failStringWithSubstring(this, "referenceA");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}
	
	@Test(expected=FailFastException.class)
	public void testStringNonEmptyWithMatchingSubstringFailMessage() {
		String referenceA = "okay";
		String substring = "ka";
		try
		{
			if(checker.isStringWithSubstring(this, referenceA, substring))
			{
				failer.failStringWithSubstring(this, "referenceA", "Extra info goes here");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}

	@Test(expected=FailFastException.class)
	public void testStringNonEmptyWithMatchingPostfixFail() {
		String referenceA = "okay";
		String substring = "ay";
		try
		{
			if(checker.isStringWithSubstring(this, referenceA, substring))
			{
				failer.failStringWithSubstring(this, "referenceA");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}
	
	@Test(expected=FailFastException.class)
	public void testStringNonEmptyWithSelfSubstringFailMessage() {
		String referenceA = "okay";
		String substring = referenceA;
		try
		{
			if(checker.isStringWithSubstring(this, referenceA, substring))
			{
				failer.failStringWithSubstring(this, "referenceA", "Extra info goes here");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}

***

*StringWithSubstringTest.testStringNonEmptyWithEmptySubstringFail: String 'referenceA'(okay) has substring().*

*StringWithSubstringTest.testStringNonEmptyWithMatchingPostfixFail: String 'referenceA'(okay) has substring(ay).*

*StringWithSubstringTest.testStringNonEmptyWithSelfSubstringFailMessage: String 'referenceA'(okay) has substring(okay). Extra info goes here.*

*StringWithSubstringTest.testStringNonEmptyWithMatchingSubstringFailMessage: String 'referenceA'(okay) has substring(ka). Extra info goes here.*

*StringWithSubstringTest.testStringEmptyWithEmptySubstringFail: String 'referenceA'() has substring().*

*StringWithSubstringTest.testStringNonEmptyWithMatchingPrefixFail: String 'referenceA'(okay) has substring(ok).*

