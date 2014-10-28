[StringWithoutPostfixTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/strings/StringWithoutPostfixTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testStringNullWithNullPostfixFail() {
		String referenceA = null;
		String referenceB = null;
		try
		{
			if(checker.isStringWithoutPostfix(this, referenceA, referenceB))
			{
				failer.failStringWithoutPostfix(this, "referenceA", "referenceB");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			throw failFastException;
		}
	}
	
	@Test(expected=FailFastException.class)
	public void testStringEmptyWithNullPostfixFail() {
		String referenceA = "";
		String referenceB = null;
		try
		{
			if(checker.isStringWithoutPostfix(this, referenceA, referenceB))
			{
				failer.failStringWithoutPostfix(this, "referenceA", "referenceB");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			throw failFastException;
		}
	}
	
	@Test(expected=FailFastException.class)
	public void testStringNonEmptyWithNullPostfixFail() {
		String referenceA = "okay";
		String referenceB = null;
		try
		{
			if(checker.isStringWithoutPostfix(this, referenceA, referenceB))
			{
				failer.failStringWithoutPostfix(this, "referenceA", "referenceB");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			throw failFastException;
		}
	}
	
	
	@Test(expected=FailFastException.class)
	public void testStringNullWithEmptyPostfixFail() {
		String referenceA = null;
		String referenceB = "";
		try
		{
			if(checker.isStringWithoutPostfix(this, referenceA, referenceB))
			{
				failer.failStringWithoutPostfix(this, "referenceA", "referenceB");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			throw failFastException;
		}
	}
	
	@Test
	public void testStringEmptyWithEmptyPostfixNoFail() {
		String referenceA = "";
		String referenceB = "";
		{
			if(checker.isStringWithoutPostfix(this, referenceA, referenceB))
			{
				failer.failStringWithoutPostfix(this, "referenceA", "referenceB");
			}
		}
		assertTrue("Expected referenceA & referenceB to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test
	public void testStringNonEmptyWithEmptyPostfixFail() {
		String referenceA = "okay";
		String referenceB = "";
		{
			if(checker.isStringWithoutPostfix(this, referenceA, referenceB))
			{
				failer.failStringWithoutPostfix(this, "referenceA", "referenceB");
			}
		}
		assertTrue("Expected referenceA & referenceB to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test(expected=FailFastException.class)
	public void testStringNonEmptyWithNonMatchingPostfixFailMessage() {
		String referenceA = "okay";
		String referenceB = "xyz";
		try
		{
			if(checker.isStringWithoutPostfix(this, referenceA, referenceB))
			{
				failer.failStringWithoutPostfix(this, "referenceA", "referenceB", "addition info");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			throw failFastException;
		}
	}
	
	@Test
	public void testStringNonEmptyWithMatchingPostfixNoFail() {
		String referenceA = "okay";
		String referenceB = "y";
		{
			if(checker.isStringWithoutPostfix(this, referenceA, referenceB))
			{
				failer.failStringWithoutPostfix(this, "referenceA", "referenceB");
			}
		}
		assertTrue("Expected referenceA & referenceB to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test
	public void testStringNonEmptyWithMatchingPostfix2NoFail() {
		String referenceA = "okay";
		String referenceB = "ay";
		{
			if(checker.isStringWithoutPostfix(this, referenceA, referenceB))
			{
				failer.failStringWithoutPostfix(this, "referenceA", "referenceB", "additional info");
			}
		}
		assertTrue("Expected referenceA & referenceB to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test
	public void testStringNonEmptyWithSelfPostfixNoFail() {
		String referenceA = "okay";
		String referenceB = referenceA;
		{
			if(checker.isStringWithoutPostfix(this, referenceA, referenceB))
			{
				failer.failStringWithoutPostfix(this, "referenceA", "referenceB", "additional info");
			}
		}
		assertTrue("Expected referenceA & referenceB to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
