[StringWithoutSubstringTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/strings/StringWithoutSubstringTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testStringNullWithNullSubstringFail() {
		String referenceA = null;
		String substring = null;
		try
		{
			if(checker.isStringWithoutSubstring(this, referenceA, substring))
			{
				failer.failStringWithoutSubstring(this, "referenceA");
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
	public void testStringEmptyWithNullSubstringFail() {
		String referenceA = "";
		String substring = null;
		try
		{
			if(checker.isStringWithoutSubstring(this, referenceA, substring))
			{
				failer.failStringWithoutSubstring(this, "referenceA");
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
	public void testStringNonEmptyWithNullSubstringFail() {
		String referenceA = "okay";
		String substring = null;
		try
		{
			if(checker.isStringWithoutSubstring(this, referenceA, substring))
			{
				failer.failStringWithoutSubstring(this, "referenceA");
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
	public void testStringNullWithEmptySubstringFail() {
		String referenceA = null;
		String substring = "";
		try
		{
			if(checker.isStringWithoutSubstring(this, referenceA, substring))
			{
				failer.failStringWithoutSubstring(this, "referenceA");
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
	public void testStringEmptyWithEmptySubstringNoFail() {
		String referenceA = "";
		String substring = "";
		{
			if(checker.isStringWithoutSubstring(this, referenceA, substring))
			{
				failer.failStringWithoutSubstring(this, "referenceA");
			}
		}
		assertTrue("Expected referenceA & substring to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test
	public void testStringNonEmptyWithEmptySubstringFail() {
		String referenceA = "okay";
		String substring = "";
		{
			if(checker.isStringWithoutSubstring(this, referenceA, substring))
			{
				failer.failStringWithoutSubstring(this, "referenceA");
			}
		}
		assertTrue("Expected referenceA & substring to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test(expected=FailFastException.class)
	public void testStringNonEmptyWithNonMatchingSubstringFailMessage() {
		String referenceA = "okay";
		String substring = "xyz";
		try
		{
			if(checker.isStringWithoutSubstring(this, referenceA, substring))
			{
				failer.failStringWithoutSubstring(this, "referenceA", "addition info");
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
	public void testStringNonEmptyWithMatchingPrefixNoFail() {
		String referenceA = "okay";
		String substring = "ka";
		{
			if(checker.isStringWithoutSubstring(this, referenceA, substring))
			{
				failer.failStringWithoutSubstring(this, "referenceA");
			}
		}
		assertTrue("Expected referenceA & substring to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test
	public void testStringNonEmptyWithMatchingSubstringNoFail() {
		String referenceA = "okay";
		String substring = "ka";
		{
			if(checker.isStringWithoutSubstring(this, referenceA, substring))
			{
				failer.failStringWithoutSubstring(this, "referenceA", "Extra info goes here");
			}
		}
		assertTrue("Expected referenceA & substring to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test
	public void testStringNonEmptyWithMatchingPostfixNoFail() {
		String referenceA = "okay";
		String substring = "ay";
		{
			if(checker.isStringWithoutSubstring(this, referenceA, substring))
			{
				failer.failStringWithoutSubstring(this, "referenceA", "Extra info goes here");
			}
		}
		assertTrue("Expected referenceA & substring to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test
	public void testStringNonEmptyWithSelfSubstringNoFail() {
		String referenceA = "okay";
		String substring = referenceA;
		{
			if(checker.isStringWithoutSubstring(this, referenceA, substring))
			{
				failer.failStringWithoutSubstring(this, "referenceA", "Extra info goes here");
			}
		}
		assertTrue("Expected referenceA & substring to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*StringWithoutSubstringTest.testStringNonEmptyWithNullSubstringFail: String 'referenceA'(okay) does NOT have substring(null).*

*StringWithoutSubstringTest.testStringNullWithNullSubstringFail: String 'referenceA'(null) does NOT have substring(null).*

*StringWithoutSubstringTest.testStringEmptyWithNullSubstringFail: String 'referenceA'() does NOT have substring(null).*

*StringWithoutSubstringTest.testStringNullWithEmptySubstringFail: String 'referenceA'(null) does NOT have substring().*

*StringWithoutSubstringTest.testStringNonEmptyWithNonMatchingSubstringFailMessage: String 'referenceA'(okay) does NOT have substring(xyz). addition info.*

